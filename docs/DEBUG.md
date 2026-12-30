<!-- SPDX-FileCopyrightText: 2026 Salvador Fandiño -->
<!-- SPDX-License-Identifier: CC0-1.0 -->

# FM-1 event entry and restart

On AC791N, identify the vector before interpreting a saved PC. The return register selected by
`rtx` does not imply that every CPU fault saves a restart address in `retx`.

| Event | Observed entry and continuation |
| --- | --- |
| `bkpt` | Vector 0; `rete` already points past the instruction. |
| `hbkpt` | Vector 0; `rete` points at the instruction. The handler set it to the continuation explicitly. |
| `syscall` | Vector 2; `reti` points past the instruction. Returning with `rti` worked. |
| `btbclr` | Vector 1; delayed illegal-instruction indication (`EMU_MSG` bit 1). |

In the [hooked RAM tests](../hw/fm1-2026-10-24-v5/README.md) [hardware], both debug instructions
worked with `rete`/`rte`. Some `reti`/`rti` attempts produced a capture but the next upload failed.
The [application handler](../hw/fm1-2026-10-24-app2/README.md) identified the `btbclr`
cause. The ROM captures alone did not establish it.

The [vector-1 experiments](../hw/fm1-2026-11-15-excprobe/README.md) [hardware] counted subsequent
marker instructions at handler entry. Misaligned word loads and stores accessed the aligned-down
address, and enabled divide-by-zero traps left a result. Seven markers executed in those trials.
FPU events usually allowed three markers; one bit-19 case left the destination untouched.
PC-limit delivery took nine instructions in the test. Later violations set `DBG_MSG` bit 12
without another entry until a write of bit 18 to `DBG_CON` (`0x01EEE344`). That bit read back
zero; bit 17 alone did not restore delivery. These counts depend on the probe sequence.

## CPU0 debug comparators on AC791N

The [FM-1 probes](https://github.com/salva/fm1-mmu/blob/808c76b6602bb73cb90ea90d3758aab8f3493040/exceptions.md)
used software-installed handlers without JTAG [fm1-debug].
Addresses here are CPU0 addresses. Counts are for the specific RAM instruction sequences.

**Instruction address.** With `BPCON` (`0x01EEF080`) reading `0x80000000`, each of
`BP0`…`BP3` (`0x01EEF088` through `0x01EEF094`) worked independently. Writing the even
store PC had no effect. Writing `PC | 1` caused vector 0 with `rete` at the store,
the original pointer and destination intact and no later marker executed. Clearing
the slots and advancing `rete` skipped the store. Clearing them and executing `rte`
with unchanged `rete` executed a postincrement store once. For all four slots the
handler could also install a missing mapping **before** the first data access:
the cursor advanced four bytes, the intended word changed and the next word survived.
The stop precedes the access. It cannot tell whether a page is missing.

**Data address.** At `0x01EEF1D4` through `0x01EEF1E0` the four words are address
high, address low, data high and data low. Equal address bounds matched a word at
that address. Watching the virtual address caught a translated store; watching its
physical backing alone missed it. With the full data interval, `ETM_CON` (`0x01EEF1C0`)
bits 11:8 set to 4, 6 or 8 selected loads, stores or both respectively. With equal
data bounds, setting bit 8 inverted the tested equality condition.

| ETM_CON | EMU_CON bit 8 | Store observation |
| --- | --- | --- |
| `0x800` | 1 | Vector 1, `EMU_MSG=0x100`, eight subsequent increments |
| `0x800` | 0 | No entry |
| `0x802` | either | Vector 0, `EMU_MSG=0`, six subsequent increments |

Both handlers saw the new value. Even vector 0 can report an already committed
operation. `WP0_PC` (`0x01EEF1E4`) retained the first match across later hits.
With trace enabled via `ETM_CON` bit 0, `ETM_PC0`…`ETM_PC3` (`0x01EEF1C4`…`0x01EEF1D0`)
held the last four taken branch targets, newest first. Trace continued after an
instruction breakpoint but stopped advancing after a data match in this run.

**Stack and repeated faults.** With `EMU_CON` bit 3 set, main code could decrement
SP to `EMU_USP_L` exactly. Moving four bytes below it by arithmetic or a push gave
vector 1, `EMU_MSG=8`, after seven markers. The push wrote memory. Changing just
the SSP floor did not produce that event. In separate paired tests, `DBG_CON` bit
18 restored a second vector-1 entry for direct and translated write guards and
invalid HMEM stores. Bit 17 alone and clearing status alone failed in all three
cases. Re-arming restored notification; the guarded stores still committed and
the invalid stores still lost their data.

See [remaining uncertainties](GAPS.md#fm-1-debug-and-fault-delivery).
