# Research: sources/linux/arch/powerpc/xmon/xmon_bpts.h

## Purpose
This header defines the storage contract for xmon’s breakpoint trampoline table shared between C and assembly.

## Important APIs/data structures
`NBPTS` fixes the maximum number of breakpoint slots at 256. In C mode, `BPT_SIZE` is defined as `sizeof(ppc_inst_t) * 2`, and `BPT_WORDS` derives the slot length in instruction words. The assembly backing store is exposed as `extern unsigned int bpt_table[NBPTS * BPT_WORDS];`.

## Control flow
There is no control flow. The header’s only logic is preprocessor branching to avoid pulling C-only types into assembly.

## Dependencies
It depends on `asm/inst.h` for `ppc_inst_t`. The split between `__ASSEMBLER__` and C mode is required because the same constants are consumed by `xmon_bpts.S` and `xmon.c`.

## Integration points
`xmon_bpts.S` uses the constants to size the reserved table, while `xmon.c` uses them to compute per-breakpoint storage and to recognize execution inside a trampoline slot.

## Risks
Any mismatch between the header and its assembly consumer would be catastrophic but subtle: builds may still succeed while runtime breakpoint offsets become wrong. The slot size assumption also bakes in the current two-word handling strategy for prefixed instructions.

## Test/build signals
The primary signal is consistent assembly/C compilation and correct symbol sizing. Runtime breakpoint insertion and single-step recovery provide the real validation.
