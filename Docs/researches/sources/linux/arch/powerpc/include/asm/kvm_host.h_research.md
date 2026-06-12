# Research: sources/linux/arch/powerpc/include/asm/kvm_host.h

## Purpose
Defines the core PowerPC KVM host-side architecture state. It is the central header for per-VM, per-vCPU, MMU, interrupt-controller, timing, secure-guest, nested-guest, and real-mode coordination structures.

## Important APIs/Data Structures
Major data structures include `struct kvm_vm_stat`, `struct kvm_vcpu_stat`, `struct revmap_entry`, `struct kvm_arch_memory_slot`, `struct kvm_hpt_info`, `struct kvm_arch`, `struct kvmppc_vpa`, `struct kvmppc_pte`, `struct kvmppc_mmu`, `struct kvmppc_slb`, `struct kvmppc_passthru_irqmap`, `struct kvmppc_ops`, and the very large `struct kvm_vcpu_arch`. Important helpers include `kvm_arch_memslots_updated()`, `kvmppc_set_host_ipi()`, `kvmppc_clear_host_ipi()`, interrupt-controller enable checks, and many HV/XICS/XIVE declarations.

## Control Flow
Control flow encoded here is mostly structural. The runtime path it supports is: VM creation populates `kvm_arch`, vCPU creation populates `kvm_vcpu_arch`, guest entry/exit updates timing and PACA-linked host state, MMU faults and dirty logging consult HPT/rmap/vPA fields, and interrupt delivery routes through MPIC/XICS/XIVE-specific state based on `irq_type` and installed `kvm_ops` callbacks.

## Dependencies
Dependencies are extensive: generic KVM headers, Book3S/BookE architecture pieces, MMU notifiers, machine-check support, guest-state buffer support, PACA/XICS/XIVE machinery, and many config symbols that prune the structure layout.

## Integration Points
This file is the integration backbone for the entire PowerPC KVM implementation. Nearly every source file in the architecture KVM tree depends on the layout and callback contracts defined here.

## Risks
Risk is correspondingly high. Structure layout drift, wrong config guards, or callback contract mismatches can break user ABI, guest entry, interrupt routing, or dirty logging. The inline host-IPI barrier logic is also subtle and explicitly documents ordering hazards that can deadlock CPUs if changed incorrectly.

## Test/Build Signals
Build signals should cover Book3S PR/HV, BookE, MPIC/XICS/XIVE, secure-guest, nested-guest, and exit-timing permutations. Runtime signals include successful guest boot, CPU kick/doorbell handling, memslot updates, interrupt delivery, nested virtualization, and secure-guest state transitions.
