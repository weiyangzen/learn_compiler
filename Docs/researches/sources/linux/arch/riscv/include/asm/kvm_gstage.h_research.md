# Research: sources/linux/arch/riscv/include/asm/kvm_gstage.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_gstage_gpa_bits`, `kvm_riscv_gstage_gpa_size`, `kvm_riscv_gstage_mode`, `kvm_riscv_gstage_init`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_gstage_gpa_bits`, `kvm_riscv_gstage_gpa_size`, `kvm_riscv_gstage_mode`, `kvm_riscv_gstage_init`, `kvm_riscv_gstage_get_leaf`, `kvm_riscv_gstage_set_pte`, `kvm_riscv_gstage_map_page`, `kvm_riscv_gstage_split_huge`, `kvm_riscv_gstage_op_pte`, `kvm_riscv_gstage_unmap_range`.
- Important data shapes include structs `struct kvm_gstage`, `struct kvm`, `struct kvm_gstage_mapping`, `struct kvm_mmu_memory_cache` and enums `enum kvm_riscv_gstage_op`.
- Notable macros/constants: `__RISCV_KVM_GSTAGE_H_`, `KVM_GSTAGE_FLAGS_LOCAL`, `kvm_riscv_gstage_index_bits`, `kvm_riscv_gstage_pgd_xbits`, `kvm_riscv_gstage_pgd_size`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_gstage_gpa_bits`, `kvm_riscv_gstage_gpa_size`, `kvm_riscv_gstage_mode`, `kvm_riscv_gstage_init`, `kvm_riscv_gstage_get_leaf`, `kvm_riscv_gstage_set_pte`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_GSTAGE_H_, ifdef  CONFIG_64BIT.

## Dependencies
- Direct includes: `linux/kvm_types.h`.
- Important build-time gates: `CONFIG_64BIT`.

## Integration Points
Integration happens through callers of `kvm_riscv_gstage_gpa_bits`, `kvm_riscv_gstage_gpa_size`, `kvm_riscv_gstage_mode`, `kvm_riscv_gstage_init`, `kvm_riscv_gstage_get_leaf`; neighbor headers such as `linux/kvm_types.h`; type contracts like `struct kvm_gstage`, `struct kvm`, `struct kvm_gstage_mapping`, `struct kvm_mmu_memory_cache`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_64BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_gstage_gpa_bits`, `kvm_riscv_gstage_gpa_size`, `kvm_riscv_gstage_mode`, `kvm_riscv_gstage_init`, `kvm_riscv_gstage_get_leaf`, `kvm_riscv_gstage_set_pte`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
