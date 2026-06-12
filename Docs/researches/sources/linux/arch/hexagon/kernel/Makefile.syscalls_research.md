# Research: sources/linux/arch/hexagon/kernel/Makefile.syscalls

## Purpose
This file declares the syscall ABI variants that Hexagon exposes to the kernel syscall-generation machinery. It is a narrow build metadata file rather than executable code.

## Important APIs/Data Structures
The only meaningful declaration is `syscall_abis_32 += hexagon time32 stat64 rlimit renameat`. That list tells the generic syscall build logic which compatibility or ABI feature tags to apply when generating tables and wrappers for the 32-bit Hexagon syscall surface.

## Control Flow
There is no runtime control flow. The only flow is Kbuild variable expansion, which feeds the syscall metadata pipeline.

## Dependencies
It depends on the generic syscall Makefile infrastructure understanding `syscall_abis_32`. The values must remain consistent with the actual table construction in `kernel/syscalltab.c` and the UAPI numbers in `include/uapi/asm/unistd.h`.

## Integration Points
This file integrates with syscall table generation for the Hexagon architecture build. It effectively annotates the syscall namespace that `syscalltab.c` later materializes.

## Risks
If the ABI tags drift from the real syscall implementation set, generated declarations or wrappers can mismatch the architecture ABI. Because the file is tiny, mistakes are easy to miss in review but can have broad syscall compatibility impact.

## Test/Build Signals
The main signal is successful syscall metadata generation during the build. Runtime failures would show as wrong compatibility behavior for the tagged syscall families.
