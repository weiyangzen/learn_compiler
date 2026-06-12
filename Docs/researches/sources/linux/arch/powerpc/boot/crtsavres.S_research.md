# Research: sources/linux/arch/powerpc/boot/crtsavres.S

## Purpose
This file supplies 32-bit PowerPC save/restore helper routines used by the compiler or linker for EABI/SVR4 style prologues and epilogues inside the boot wrapper.

## Important APIs / Data Structures
It exports `_savegpr_*`, `_save32gpr_*`, `_restgpr_*`, `_rest32gpr_*`, and `_restgpr_*_x` entrypoints for registers 14 through 31. The file is pure assembly and has no aggregate data structures.

## Control Flow
Each symbol is part of a falling-through sequence: entering at `_savegpr_14` stores registers 14-31, entering later stores a suffix, and likewise for restore sequences. The `_x` variants additionally restore LR from the caller frame and reset `r1` before returning.

## Dependencies
It is only valid on PPC32; the file explicitly errors out on PPC64 because linker-provided save/restore functions are used there. It is built into the boot-wrapper runtime when `CONFIG_PPC64_BOOT_WRAPPER` is not set.

## Integration Points
`arch/powerpc/Makefile` also references `crtsavres.o` for module linkage when the linker cannot provide save/restore functions. In the boot wrapper, this file supports compiler-generated function prologues/epilogues for code built under the standalone runtime.

## Risks
These helpers must exactly match ABI frame layout expectations. Any mismatch corrupts preserved registers or return state and can produce failures that are hard to debug in early boot code.

## Test / Build Signals
Build signal is successful PPC32 assembly and linkage into the wrapper. Runtime confidence comes indirectly from normal execution of wrapper C code compiled with save/restore helper calls.
