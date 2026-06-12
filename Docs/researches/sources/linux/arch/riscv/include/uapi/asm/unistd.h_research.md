# Research: sources/linux/arch/riscv/include/uapi/asm/unistd.h

## Purpose
Publishes the userspace-visible RISC-V ABI for `unistd.h`, so libc, debuggers, VMMs, loaders, or applications can agree with the kernel on constants and structure layout.

## Important APIs/Data Structures
- The file is mostly declarative metadata; its main API surface is the set of constants and compile-time contracts consumed by neighboring RISC-V code.

## Control Flow
The file itself does not execute code inside the kernel. Its control flow is indirect: userspace fills the published structs or uses the published constants, and kernel entry points interpret that ABI contract later.

## Dependencies
- Explicit includes: `asm/bitsperlong.h`, `asm/unistd_64.h`, `asm/unistd_32.h`.

## Integration Points
Integrated through `headers_install` and the relevant syscall, ptrace, ELF, KVM, or signal-handling entry points. Any userspace consumer that assumes a stable RISC-V ABI depends on this file matching the kernel implementation.

## Risks
The primary risk is ABI drift. Changing structure layout, enum numbering, or macro meanings here breaks userspace even if the kernel still builds.

## Test/Build Signals
Best signals come from `headers_install`, ABI-sensitive selftests, libc or toolchain builds, and runtime tests of the syscalls or ioctls that consume these definitions.
