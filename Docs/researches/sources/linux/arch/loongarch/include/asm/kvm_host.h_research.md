# Research: sources/linux/arch/loongarch/include/asm/kvm_host.h

## Purpose
Defines the LoongArch-side contract for LoongArch KVM host state. The file comment highlights copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __KVM_HAVE_ARCH_INTC_INITIALIZED, KVM_GET_IOC_CSR_IDX, KVM_GET_IOC_CPUCFG_IDX, KVM_MAX_VCPUS, KVM_MAX_CPUCFG_REGS, KVM_HALT_POLL_NS_DEFAULT, KVM_REQ_TLB_FLUSH_GPA, KVM_REQ_STEAL_UPDATE, KVM_REQ_PMU, KVM_REQ_AUX_LOAD
- structs: kvm_vm_stat, kvm_vm_stat_generic, kvm_vcpu_stat, kvm_vcpu_stat_generic, kvm_arch_memory_slot, kvm_context, kvm_vcpu, kvm_world_switch
- enums: emulation_result, hrtimer_restart
- functions/hooks: readl_sw_gcsr, writel_sw_gcsr, kvm_guest_has_msgint, kvm_guest_has_fpu, kvm_guest_has_lsx, kvm_guest_has_lasx, kvm_guest_has_lbt, kvm_guest_has_pmu, kvm_get_pmu_num, kvm_vm_support

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <linux/cpumask.h>, <linux/hrtimer.h>, <linux/interrupt.h>, <linux/kvm.h>, <linux/kvm_types.h>, <linux/mutex.h>, <linux/perf_event.h>, <linux/spinlock.h>, <linux/threads.h>, <linux/types.h>, <asm/inst.h>, <asm/kvm_mmu.h>
- externally provided symbols: vpid_mask, kvm_loongarch_ops

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
