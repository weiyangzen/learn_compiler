# Research: sources/linux/arch/riscv/include/uapi/asm/ptrace.h

## Purpose
Publishes the userspace ptrace and signal-frame register ABI for RISC-V, including GPRs, FP state, vector state, and user CFI state.

## Important APIs/Data Structures
- Key types or ABI containers include `struct pt_regs`, `struct user_regs_struct`, `struct __riscv_f_ext_state`, `struct __riscv_d_ext_state`, `struct __riscv_q_ext_state`, `struct __riscv_ctx_hdr`.
- Notable constants or macros include `_UAPI_ASM_RISCV_PTRACE_H`, `PTRACE_GETFDPIC`, `PTRACE_GETFDPIC_EXEC`, `PTRACE_GETFDPIC_INTERP`, `RISCV_MAX_VLENB`, `PTRACE_CFI_BRANCH_LANDING_PAD_EN_BIT`.

## Control Flow
The file itself does not execute code inside the kernel. Its control flow is indirect: userspace fills the published structs or uses the published constants, and kernel entry points interpret that ABI contract later.

## Dependencies
- Explicit includes: `linux/types.h`, `linux/const.h`.

## Integration Points
Integrated through `headers_install` and the relevant syscall, ptrace, ELF, KVM, or signal-handling entry points. Any userspace consumer that assumes a stable RISC-V ABI depends on this file matching the kernel implementation.

## Risks
The primary risk is ABI drift. Changing structure layout, enum numbering, or macro meanings here breaks userspace even if the kernel still builds.

## Test/Build Signals
Best signals come from `headers_install`, ABI-sensitive selftests, libc or toolchain builds, and runtime tests of the syscalls or ioctls that consume these definitions.
