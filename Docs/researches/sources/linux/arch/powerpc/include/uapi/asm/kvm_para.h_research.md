# Research: sources/linux/arch/powerpc/include/uapi/asm/kvm_para.h

## Purpose
Defines the PowerPC userspace ABI surface for this topic, exporting constants, structure layouts, or ioctl/syscall-facing contracts that user programs and libc must match exactly.

## Important APIs/Data Structures
- Key macros: _UAPI__POWERPC_KVM_PARA_H__, KVM_SC_MAGIC_R0, KVM_HCALL_TOKEN(num), KVM_FEATURE_MAGIC_PAGE, KVM_MAGIC_FEAT_SR, KVM_MAGIC_FEAT_MAS0_TO_SPRG7, MAGIC_PAGE_FLAG_NOT_MAPPED_NX
- Declared types: struct kvm_vcpu_arch_shared

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/types.h>, #include <asm/epapr_hcalls.h>
- Notable compile-time symbols: _UAPI__POWERPC_KVM_PARA_H__, KVM_SC_MAGIC_R0, KVM_HCALL_TOKEN(num), KVM_FEATURE_MAGIC_PAGE, KVM_MAGIC_FEAT_SR, KVM_MAGIC_FEAT_MAS0_TO_SPRG7, MAGIC_PAGE_FLAG_NOT_MAPPED_NX

## Integration Points
This header integrates with the PowerPC userspace ABI, libc headers, syscall/ioctl consumers, and kernel code that copies or interprets the exported structures and constants. Direct includes: #include <linux/types.h>, #include <asm/epapr_hcalls.h>

## Risks
UAPI changes are compatibility sensitive: field reordering, constant changes, or size/alignment mistakes can break userspace even if the kernel still builds. The main risk is ABI drift between this header and the implementation that consumes it.

## Test/Build Signals
Build signals include successful header export and compilation of kernel/userspace consumers. Runtime signals depend on the associated syscalls, ioctls, or ABI structures behaving correctly in compatibility and native modes.
