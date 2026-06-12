# Research: sources/linux/arch/riscv/include/uapi/asm/ucontext.h

## Purpose
Publishes the userspace-visible RISC-V ABI for `ucontext.h`, so libc, debuggers, VMMs, loaders, or applications can agree with the kernel on constants and structure layout.

## Important APIs/Data Structures
- Key types or ABI containers include `struct ucontext`, `struct sigcontext`.
- Notable constants or macros include `_UAPI_ASM_RISCV_UCONTEXT_H`.

## Control Flow
The file itself does not execute code inside the kernel. Its control flow is indirect: userspace fills the published structs or uses the published constants, and kernel entry points interpret that ABI contract later.

## Dependencies
- Explicit includes: `linux/types.h`.

## Integration Points
Integrated through `headers_install` and the relevant syscall, ptrace, ELF, KVM, or signal-handling entry points. Any userspace consumer that assumes a stable RISC-V ABI depends on this file matching the kernel implementation.

## Risks
The primary risk is ABI drift. Changing structure layout, enum numbering, or macro meanings here breaks userspace even if the kernel still builds.

## Test/Build Signals
Best signals come from `headers_install`, ABI-sensitive selftests, libc or toolchain builds, and runtime tests of the syscalls or ioctls that consume these definitions.
