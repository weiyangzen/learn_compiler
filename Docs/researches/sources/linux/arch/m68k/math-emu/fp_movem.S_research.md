# Research: sources/linux/arch/m68k/math-emu/fp_movem.S

## Purpose
This file emulates the `fmovem` family for bulk transfer of FP data registers or FP control registers between the emulated FPU state and memory or general registers.

## Important APIs/Data Structures
Exported entry points are `fp_fmovem_fp` for FP data registers and `fp_fmovem_cr` for control-register moves. The file uses decode-control flags `do_fmovem` and `do_fmovem_cr`, register masks extracted from the opcode, and FPU state regions such as `FPD_FPREG`, `FPD_FPCR`, `FPD_FPSR`, and `FPD_FPIAR`.

## Control Flow
`fp_fmovem_fp` decodes either a static or dynamic register mask, counts active registers, determines incremental or decremental traversal, decodes the memory effective address, and then loops over the selected FP registers moving 12-byte extended values either from memory into the emulated register file or from the register file out to memory. `fp_fmovem_cr` handles the smaller control-register subset, allowing direct moves through data or address registers in addition to memory forms. After control-register writes, it sanitizes `FPCR`/`FPSR` bits and derives cached rounding-mode and precision fields inside `FPDATA`.

## Dependencies
Dependencies include `fp_decode.h`, `fp_entry.S` register helpers, `fp_util.S` common exit labels, user-memory access helpers, and the detailed layout of the emulated FPU state block.

## Integration Points
`fp_scan.S` dispatches `fmovem` opcodes here. The control-register postprocessing feeds directly into later arithmetic behavior because rounding mode and precision in `FPDATA` are updated from `FPCR`.

## Risks
Register-mask direction handling is subtle, especially for predecrement versus postincrement encodings and dynamic masks sourced from data registers. A wrong stride or register ordering would corrupt the emulated register file silently. The code also treats immediate control-register loads specially and leaves some paths under `#if 0`, so unsupported edge cases may remain.

## Test/Build Signals
Build signal: successful assembly with shared decode macros enabled in `fmovem` mode. Runtime signals include correct bulk state save/restore, preserved register ordering, and accurate propagation of `FPCR` rounding/precision settings after control-register moves.
