# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/restore_vfp_d8_d15_regs.S

## Purpose
Restores VFP callee-save registers `d8` through `d15` for Thumb-1 exception/unwind prologues and epilogues.

## Important APIs/Data Structures
Exports private helper `__restore_vfp_d8_d15_regs`. The key instruction is `vldmia` on `sp` followed by `bx lr`.

## Control Flow
The routine is a straight-line register stack operation: adjust/use the stack through the VFP load/store multiple instruction and return to the caller.

## Dependencies
Includes `../assembly.h`. It depends on VFP register access being assembled in ARM-capable code even when the surrounding Thumb-1 code cannot encode those operations directly.

## Integration Points
C++ exception paths using setjmp/longjmp style unwinding can call these helpers from compiler-generated prologues/epilogues to preserve VFP state.

## Risks
Risks are stack alignment, exact register range preservation, using the matching save and restore order, and only emitting calls when VFP registers exist.

## Test/Build Signals
Build signals are private symbol emission and VFP instruction assembly. Runtime tests should verify `d8`-`d15` survive an exception/unwind path and that the stack pointer is restored exactly.

## Source Notes
This report is based on the listed file only. The file has 35 source lines. Exported or macro-level symbols detected here: `__restore_vfp_d8_d15_regs`. Includes detected here: `../assembly.h`.
