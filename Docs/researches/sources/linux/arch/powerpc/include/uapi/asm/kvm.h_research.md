# Research: sources/linux/arch/powerpc/include/uapi/asm/kvm.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: __LINUX_KVM_POWERPC_H, __KVM_HAVE_SPAPR_TCE, __KVM_HAVE_PPC_SMT, __KVM_HAVE_IRQCHIP, __KVM_HAVE_IRQ_LINE, KVM_COALESCED_MMIO_PAGE_OFFSET, KVM_SREGS_E_IMPL_NONE, KVM_SREGS_E_IMPL_FSL
- Declared types: struct kvm_regs, struct kvm_sregs, struct kvm_fpu, struct kvm_debug_exit_arch, struct kvm_guest_debug_arch, struct kvm_sync_regs, struct kvm_create_spapr_tce, struct kvm_create_spapr_tce_64

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/types.h>
- Notable compile-time symbols: __LINUX_KVM_POWERPC_H, __KVM_HAVE_SPAPR_TCE, __KVM_HAVE_PPC_SMT, __KVM_HAVE_IRQCHIP, __KVM_HAVE_IRQ_LINE, KVM_COALESCED_MMIO_PAGE_OFFSET, KVM_SREGS_E_IMPL_NONE, KVM_SREGS_E_IMPL_FSL, KVM_SREGS_E_FSL_PIDn, KVM_RUN_PPC_NMI_DISP_MASK

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Direct includes: #include <linux/types.h>

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
