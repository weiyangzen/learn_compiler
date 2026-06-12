# Research: sources/linux/arch/riscv/include/uapi/asm/kvm.h

## Purpose
Publishes the userspace KVM ABI for RISC-V: register groups, ISA/SBI extension ids, timer/CSR structs, and `KVM_GET_ONE_REG` numbering.

## Important APIs/Data Structures
- Key types or ABI containers include `struct kvm_regs`, `struct kvm_fpu`, `struct kvm_debug_exit_arch`, `struct kvm_guest_debug_arch`, `struct kvm_sync_regs`, `struct kvm_sregs`.
- Notable constants or macros include `__LINUX_KVM_RISCV_H`, `__KVM_HAVE_IRQ_LINE`, `KVM_COALESCED_MMIO_PAGE_OFFSET`, `KVM_DIRTY_LOG_PAGE_OFFSET`, `KVM_INTERRUPT_SET`, `KVM_INTERRUPT_UNSET`.

## Control Flow
The file itself does not execute code inside the kernel. Its control flow is indirect: userspace fills the published structs or uses the published constants, and kernel entry points interpret that ABI contract later.

## Dependencies
- Explicit includes: `linux/types.h`, `asm/bitsperlong.h`, `asm/ptrace.h`.

## Integration Points
Integrated through `headers_install` and the relevant syscall, ptrace, ELF, KVM, or signal-handling entry points. Any userspace consumer that assumes a stable RISC-V ABI depends on this file matching the kernel implementation.

## Risks
The primary risk is ABI drift. Changing structure layout, enum numbering, or macro meanings here breaks userspace even if the kernel still builds.

## Test/Build Signals
Best signals come from `headers_install`, ABI-sensitive selftests, libc or toolchain builds, and runtime tests of the syscalls or ioctls that consume these definitions.
