# Research: sources/linux/arch/riscv/include/uapi/asm/elf.h

## Purpose
Publishes the RISC-V ELF ABI details used by loaders, linkers, and the kernel ELF code, including relocation numbers and hardware capability values.

## Important APIs/Data Structures
- Key types or ABI containers include `struct user_regs_struct`, `union __riscv_fp_state`, `struct __riscv_d_ext_state`.
- Notable constants or macros include `_UAPI_ASM_RISCV_ELF_H`, `ELF_NGREG`, `ELF_NFPREG`, `ELF_RISCV_R_SYM`, `ELF_RISCV_R_TYPE`, `R_RISCV_NONE`.

## Control Flow
The file itself does not execute code inside the kernel. Its control flow is indirect: userspace fills the published structs or uses the published constants, and kernel entry points interpret that ABI contract later.

## Dependencies
- Explicit includes: `asm/ptrace.h`.

## Integration Points
Integrated through `headers_install` and the relevant syscall, ptrace, ELF, KVM, or signal-handling entry points. Any userspace consumer that assumes a stable RISC-V ABI depends on this file matching the kernel implementation.

## Risks
The primary risk is ABI drift. Changing structure layout, enum numbering, or macro meanings here breaks userspace even if the kernel still builds.

## Test/Build Signals
Best signals come from `headers_install`, ABI-sensitive selftests, libc or toolchain builds, and runtime tests of the syscalls or ioctls that consume these definitions.
