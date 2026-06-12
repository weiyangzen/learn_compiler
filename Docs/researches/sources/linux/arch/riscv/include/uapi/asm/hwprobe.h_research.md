# Research: sources/linux/arch/riscv/include/uapi/asm/hwprobe.h

## Purpose
Publishes the userspace `riscv_hwprobe` ABI keys and bitfields that describe vendor ids, base behavior, ISA extensions, and CPU-performance traits.

## Important APIs/Data Structures
- Key types or ABI containers include `struct riscv_hwprobe`.
- Notable constants or macros include `_UAPI_ASM_HWPROBE_H`, `RISCV_HWPROBE_KEY_MVENDORID`, `RISCV_HWPROBE_KEY_MARCHID`, `RISCV_HWPROBE_KEY_MIMPID`, `RISCV_HWPROBE_KEY_BASE_BEHAVIOR`, `RISCV_HWPROBE_BASE_BEHAVIOR_IMA`.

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
