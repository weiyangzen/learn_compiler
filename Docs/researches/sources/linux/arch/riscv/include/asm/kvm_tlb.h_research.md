# Research: sources/linux/arch/riscv/include/asm/kvm_tlb.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_local_hfence_gvma_vmid_gpa`, `kvm_riscv_local_hfence_gvma_vmid_all`, `kvm_riscv_local_hfence_gvma_gpa`, `kvm_riscv_local_hfence_gvma_all`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_local_hfence_gvma_vmid_gpa`, `kvm_riscv_local_hfence_gvma_vmid_all`, `kvm_riscv_local_hfence_gvma_gpa`, `kvm_riscv_local_hfence_gvma_all`, `kvm_riscv_local_hfence_vvma_asid_gva`, `kvm_riscv_local_hfence_vvma_asid_all`, `kvm_riscv_local_hfence_vvma_gva`, `kvm_riscv_local_hfence_vvma_all`, `kvm_riscv_local_tlb_sanitize`, `kvm_riscv_tlb_flush_process`.
- Important data shapes include structs `struct kvm_riscv_hfence`, `struct kvm_vcpu`, `struct kvm` and enums `enum kvm_riscv_hfence_type`.
- Notable macros/constants: `__RISCV_KVM_TLB_H_`, `KVM_RISCV_VCPU_MAX_HFENCE`, `KVM_RISCV_GSTAGE_TLB_MIN_ORDER`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_local_hfence_gvma_vmid_gpa`, `kvm_riscv_local_hfence_gvma_vmid_all`, `kvm_riscv_local_hfence_gvma_gpa`, `kvm_riscv_local_hfence_gvma_all`, `kvm_riscv_local_hfence_vvma_asid_gva`, `kvm_riscv_local_hfence_vvma_asid_all`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_TLB_H_.

## Dependencies
- Direct includes: `linux/kvm_types.h`.

## Integration Points
Integration happens through callers of `kvm_riscv_local_hfence_gvma_vmid_gpa`, `kvm_riscv_local_hfence_gvma_vmid_all`, `kvm_riscv_local_hfence_gvma_gpa`, `kvm_riscv_local_hfence_gvma_all`, `kvm_riscv_local_hfence_vvma_asid_gva`; neighbor headers such as `linux/kvm_types.h`; type contracts like `struct kvm_riscv_hfence`, `struct kvm_vcpu`, `struct kvm`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_local_hfence_gvma_vmid_gpa`, `kvm_riscv_local_hfence_gvma_vmid_all`, `kvm_riscv_local_hfence_gvma_gpa`, `kvm_riscv_local_hfence_gvma_all`, `kvm_riscv_local_hfence_vvma_asid_gva`, `kvm_riscv_local_hfence_vvma_asid_all`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
