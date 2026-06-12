# Research: sources/linux/arch/riscv/include/asm/kvm_mmu.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_mmu_ioremap`, `kvm_riscv_mmu_iounmap`, `kvm_riscv_mmu_map`, `kvm_riscv_mmu_alloc_pgd`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_mmu_ioremap`, `kvm_riscv_mmu_iounmap`, `kvm_riscv_mmu_map`, `kvm_riscv_mmu_alloc_pgd`, `kvm_riscv_mmu_free_pgd`, `kvm_riscv_mmu_update_hgatp`.
- Important data shapes include structs `struct kvm`, `struct kvm_vcpu`, `struct kvm_memory_slot`, `struct kvm_gstage_mapping`.
- Notable macros/constants: `__RISCV_KVM_MMU_H_`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_mmu_ioremap`, `kvm_riscv_mmu_iounmap`, `kvm_riscv_mmu_map`, `kvm_riscv_mmu_alloc_pgd`, `kvm_riscv_mmu_free_pgd`, `kvm_riscv_mmu_update_hgatp`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_MMU_H_.

## Dependencies
- Direct includes: `asm/kvm_gstage.h`.

## Integration Points
Integration happens through callers of `kvm_riscv_mmu_ioremap`, `kvm_riscv_mmu_iounmap`, `kvm_riscv_mmu_map`, `kvm_riscv_mmu_alloc_pgd`, `kvm_riscv_mmu_free_pgd`; neighbor headers such as `asm/kvm_gstage.h`; type contracts like `struct kvm`, `struct kvm_vcpu`, `struct kvm_memory_slot`, `struct kvm_gstage_mapping`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_mmu_ioremap`, `kvm_riscv_mmu_iounmap`, `kvm_riscv_mmu_map`, `kvm_riscv_mmu_alloc_pgd`, `kvm_riscv_mmu_free_pgd`, `kvm_riscv_mmu_update_hgatp`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
