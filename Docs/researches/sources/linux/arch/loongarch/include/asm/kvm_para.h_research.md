# Research: sources/linux/arch/loongarch/include/asm/kvm_para.h

## Purpose
Defines the LoongArch-side contract for KVM paravirtual guest ABI. The file comment highlights hypercall code field.

## Important APIs/Data Structures
- macros/constants: HYPERVISOR_KVM, HYPERVISOR_VENDOR_SHIFT, HYPERCALL_ENCODE, KVM_HCALL_CODE_SERVICE, KVM_HCALL_CODE_SWDBG, KVM_HCALL_CODE_USER_SERVICE, KVM_HCALL_SERVICE, KVM_HCALL_FUNC_IPI, KVM_HCALL_FUNC_NOTIFY, KVM_HCALL_SWDBG
- structs: kvm_steal_time
- functions/hooks: kvm_hypercall0, kvm_hypercall1, kvm_hypercall2, kvm_hypercall3, kvm_hypercall4, kvm_hypercall5, kvm_para_available, kvm_arch_para_features, kvm_arch_para_hints, kvm_check_and_clear_guest_paused
- inline ISA operations: hvcl

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <uapi/asm/kvm_para.h>
- configuration toggles referenced directly: CONFIG_PARAVIRT

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
