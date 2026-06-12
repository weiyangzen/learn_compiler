# Research: sources/linux/arch/powerpc/xmon/xmon_bpts.S

## Purpose
This file reserves the backing storage used by xmon to emulate breakpoint instructions safely, especially for prefixed PowerPC instructions that span multiple words.

## Important APIs/data structures
It defines the global symbol `bpt_table`, aligned to 64 bytes, with size `NBPTS * BPT_SIZE`. The size constants come from `xmon_bpts.h`.

## Control flow
There is no runtime logic. The assembler emits a `.space` block after forcing `.align 6`, which guarantees 64-byte alignment.

## Dependencies
It depends on PowerPC asm support headers and `xmon_bpts.h` for `NBPTS` and `BPT_SIZE`. The alignment rule is documented in the file comment: prefixed instructions may not cross 64-byte boundaries.

## Integration points
`xmon.c` maps each software breakpoint slot to a slice of `bpt_table` and uses that storage to hold copied instructions plus trap replacements. `in_breakpoint_table()` also uses the symbol range to detect when execution is inside a breakpoint trampoline slot.

## Risks
The file is small but layout-critical. If alignment or slot sizing drifts from xmon’s expectations, prefixed instruction breakpoints can become invalid or undetectable, causing false matches or corrupt single-step behavior.

## Test/build signals
Build success means the symbol is emitted with the expected size and alignment. Runtime evidence comes from successful software breakpoint handling, especially on kernels using prefixed instructions.
