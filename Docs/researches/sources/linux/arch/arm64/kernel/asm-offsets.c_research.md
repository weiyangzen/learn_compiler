# Research: sources/linux/arch/arm64/kernel/asm-offsets.c

## Purpose
- Generates assembly-visible structure offsets and constants for ARM64 low-level assembly code.

## Important APIs/data structures
- The single `main()` function emits `DEFINE()` records for task_struct, thread_info, pt_regs, ftrace, KVM, CPU suspend, SMCCC, hibernation, ptrauth, kexec, and other structure members.
- Conditional blocks add offsets only when the corresponding config features are enabled.

## Control flow
- During the build, this C program is compiled and executed; its stdout becomes an assembler include file consumed by hand-written assembly.

## Dependencies
- Depends on many kernel internal structure definitions and on `linux/kbuild.h` macros that print offsets in the expected format.

## Integration points
- This file is the bridge that keeps low-level assembly synchronized with C structure layouts without duplicating offsets manually.

## Risks
- If a structure member is renamed or retyped without updating this generator, assembly code can continue to compile against stale generated offsets until the next rebuild catches it.
- Because output is config-dependent, assembly consumers must match the same config assumptions.

## Test/build signals
- Successful generation of the offsets header and subsequent assembly compilation are the key build signals.
