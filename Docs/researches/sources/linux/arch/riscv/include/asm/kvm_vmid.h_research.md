# Research: sources/linux/arch/riscv/include/asm/kvm_vmid.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_gstage_vmid_bits`, `kvm_riscv_gstage_vmid_init`, `kvm_riscv_gstage_vmid_ver_changed`, `kvm_riscv_gstage_vmid_update`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_gstage_vmid_bits`, `kvm_riscv_gstage_vmid_init`, `kvm_riscv_gstage_vmid_ver_changed`, `kvm_riscv_gstage_vmid_update`.
- Important data shapes include structs `struct kvm_vmid`, `struct kvm`, `struct kvm_vcpu`.
- Notable macros/constants: `__RISCV_KVM_VMID_H_`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_gstage_vmid_bits`, `kvm_riscv_gstage_vmid_init`, `kvm_riscv_gstage_vmid_ver_changed`, `kvm_riscv_gstage_vmid_update`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_VMID_H_.

## Dependencies
- Direct includes: `linux/kvm_types.h`.

## Integration Points
Integration happens through callers of `kvm_riscv_gstage_vmid_bits`, `kvm_riscv_gstage_vmid_init`, `kvm_riscv_gstage_vmid_ver_changed`, `kvm_riscv_gstage_vmid_update`; neighbor headers such as `linux/kvm_types.h`; type contracts like `struct kvm_vmid`, `struct kvm`, `struct kvm_vcpu`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_gstage_vmid_bits`, `kvm_riscv_gstage_vmid_init`, `kvm_riscv_gstage_vmid_ver_changed`, `kvm_riscv_gstage_vmid_update`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
