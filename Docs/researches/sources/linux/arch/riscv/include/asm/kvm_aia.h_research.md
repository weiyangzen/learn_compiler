# Research: sources/linux/arch/riscv/include/asm/kvm_aia.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_aia_flush_interrupts`, `kvm_riscv_vcpu_aia_sync_interrupts`, `kvm_riscv_vcpu_aia_imsic_has_interrupt`, `kvm_riscv_vcpu_aia_imsic_load`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_aia_flush_interrupts`, `kvm_riscv_vcpu_aia_sync_interrupts`, `kvm_riscv_vcpu_aia_imsic_has_interrupt`, `kvm_riscv_vcpu_aia_imsic_load`, `kvm_riscv_vcpu_aia_imsic_put`, `kvm_riscv_vcpu_aia_imsic_release`, `kvm_riscv_vcpu_aia_imsic_update`, `kvm_riscv_vcpu_aia_imsic_rmw`, `kvm_riscv_aia_imsic_rw_attr`, `kvm_riscv_aia_imsic_has_attr`.
- Important data shapes include structs `struct kvm_aia`, `struct kvm_vcpu_aia_csr`, `struct kvm_vcpu_aia`, `struct kvm_device_ops`, `struct kvm_vcpu`, `struct kvm`, `struct kvm_msi`.
- Notable macros/constants: `__KVM_RISCV_AIA_H`, `KVM_RISCV_AIA_UNDEF_ADDR`, `kvm_riscv_aia_initialized`, `irqchip_in_kernel`, `kvm_riscv_aia_available`, `KVM_RISCV_AIA_IMSIC_TOPEI`, `KVM_RISCV_VCPU_AIA_CSR_FUNCS`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_aia_flush_interrupts`, `kvm_riscv_vcpu_aia_sync_interrupts`, `kvm_riscv_vcpu_aia_imsic_has_interrupt`, `kvm_riscv_vcpu_aia_imsic_load`, `kvm_riscv_vcpu_aia_imsic_put`, `kvm_riscv_vcpu_aia_imsic_release`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_RISCV_AIA_H, ifdef  CONFIG_32BIT.

## Dependencies
- Direct includes: `linux/jump_label.h`, `linux/kvm_types.h`, `asm/csr.h`.
- Important build-time gates: `CONFIG_32BIT`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_aia_flush_interrupts`, `kvm_riscv_vcpu_aia_sync_interrupts`, `kvm_riscv_vcpu_aia_imsic_has_interrupt`, `kvm_riscv_vcpu_aia_imsic_load`, `kvm_riscv_vcpu_aia_imsic_put`; neighbor headers such as `linux/jump_label.h`, `linux/kvm_types.h`, `asm/csr.h`; type contracts like `struct kvm_aia`, `struct kvm_vcpu_aia_csr`, `struct kvm_vcpu_aia`, `struct kvm_device_ops`, `struct kvm_vcpu`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_32BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_aia_flush_interrupts`, `kvm_riscv_vcpu_aia_sync_interrupts`, `kvm_riscv_vcpu_aia_imsic_has_interrupt`, `kvm_riscv_vcpu_aia_imsic_load`, `kvm_riscv_vcpu_aia_imsic_put`, `kvm_riscv_vcpu_aia_imsic_release`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
