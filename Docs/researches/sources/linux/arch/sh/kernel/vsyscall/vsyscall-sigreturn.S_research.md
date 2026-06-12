# Research: sources/linux/arch/sh/kernel/vsyscall/vsyscall-sigreturn.S

## Purpose
- Implements SH userspace-facing vsyscall stubs and associated ELF notes/binary wrappers in assembly.

## Important APIs/Data Structures
- Important entry labels include __kernel_sigreturn, __kernel_rt_sigreturn.
- Key assembler labels include __kernel_sigreturn, __kernel_rt_sigreturn.

## Control Flow
- Execution enters the exported signal-return stub, loads the trap number, and issues `trapa #0x10` to hand control back to the kernel for signal frame teardown.

## Dependencies
- Includes architecture and kernel interfaces: asm/unistd.h.
- Depends on SH assembler macros, linker placement, and the surrounding vsyscall build rules.

## Integration Points
- Used by signal delivery/return paths that need a stable user-visible trampoline address.

## Risks
- These stubs are ABI-sensitive: register conventions, trap numbers, and symbol boundaries must remain exact.

## Test/Build Signals
- File size is 75 lines, which is a rough signal of maintenance complexity and review surface.
- Main build signals are exported labels and successful assembly/link into the vsyscall blob.
