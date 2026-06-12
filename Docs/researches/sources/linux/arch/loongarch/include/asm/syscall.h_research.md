# Research: sources/linux/arch/loongarch/include/asm/syscall.h

## Purpose
Implements syscall-number, argument, return-value, and rollback helpers over `struct pt_regs` for tracing, seccomp, audit, and restart paths.

## Important APIs/Data Structures
Key types: `task_struct`, `pt_regs`. Notable macros/constants: `__ASM_LOONGARCH_SYSCALL_H`.

## Control Flow
The header is mostly compile-time structure: consumers pick macros, constants, and declarations from it rather than calling a central runtime function. Behavior changes materially under configuration guards such as `CONFIG_32BIT`.

## Dependencies
Direct dependencies visible in this file include `linux/compiler.h`, `uapi/linux/audit.h`, `linux/elf-em.h`, `linux/kernel.h`, `linux/sched.h`, `linux/uaccess.h`, `asm/ptrace.h`, `asm/unistd.h`. Important configuration gates are `CONFIG_32BIT`.

## Integration Points
It forms part of the debugger/syscall/signal ABI seam, so ptrace, audit, seccomp, signal delivery, and low-level debuggers depend on it.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
