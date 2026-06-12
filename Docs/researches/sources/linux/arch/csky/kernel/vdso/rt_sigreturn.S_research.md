# Research: sources/linux/arch/csky/kernel/vdso/rt_sigreturn.S

## Purpose
This assembly source implements low-level architecture glue in `sources/linux/arch/csky/kernel/vdso/rt_sigreturn.S`. It provides symbols, instruction sequences, or section contents that cannot be expressed safely in C and that must match the processor ABI exactly.

## Important APIs/Data Structures
Direct dependencies exposed in the file include `linux/linkage.h`, `asm/unistd.h`, and `abi/vdso.h`.

## Control Flow
Execution begins at named assembly entry symbols, then proceeds through explicit register, stack, and branch sequences. Because the file works at ABI level, ordering is determined entirely by the instruction stream and section placement.

## Dependencies
Header-level dependencies: `linux/linkage.h`, `asm/unistd.h`, and `abi/vdso.h`.

## Integration Points
This assembly artifact integrates at ABI boundaries: boot code, exception vectors, VDSO consumers, or probe infrastructure rely on its exact exported symbol layout and instruction encoding.

## Risks
Assembly is fragile to calling-convention drift, relocation mistakes, and instruction encoding errors; failures often surface as early boot hangs or corrupted control flow.

## Test/Build Signals
Signals are successful assembly/link, booting far enough to execute the symbol path, and any subsystem tests that traverse the entry sequence.
