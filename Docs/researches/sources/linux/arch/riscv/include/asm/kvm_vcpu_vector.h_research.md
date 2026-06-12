# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_vector.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `__kvm_riscv_vector_save`, `__kvm_riscv_vector_restore`, `kvm_riscv_vcpu_vector_reset`, `kvm_riscv_vcpu_guest_vector_save`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__kvm_riscv_vector_save`, `__kvm_riscv_vector_restore`, `kvm_riscv_vcpu_vector_reset`, `kvm_riscv_vcpu_guest_vector_save`, `kvm_riscv_vcpu_guest_vector_restore`, `kvm_riscv_vcpu_host_vector_save`, `kvm_riscv_vcpu_host_vector_restore`, `kvm_riscv_vcpu_alloc_vector_context`, `kvm_riscv_vcpu_free_vector_context`, `kvm_riscv_vcpu_get_reg_vector`.
- Important data shapes include structs `struct kvm_cpu_context`, `struct kvm_vcpu`, `struct kvm_one_reg`.
- Notable macros/constants: `__KVM_VCPU_RISCV_VECTOR_H`.

## Control Flow
This file exposes behavior through helpers such as `__kvm_riscv_vector_save`, `__kvm_riscv_vector_restore`, `kvm_riscv_vcpu_vector_reset`, `kvm_riscv_vcpu_guest_vector_save`, `kvm_riscv_vcpu_guest_vector_restore`, `kvm_riscv_vcpu_host_vector_save`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_VECTOR_H, ifdef  CONFIG_RISCV_ISA_V.

## Dependencies
- Direct includes: `linux/types.h`, `asm/vector.h`, `asm/kvm_host.h`.
- Important build-time gates: `CONFIG_RISCV_ISA_V`.

## Integration Points
Integration happens through callers of `__kvm_riscv_vector_save`, `__kvm_riscv_vector_restore`, `kvm_riscv_vcpu_vector_reset`, `kvm_riscv_vcpu_guest_vector_save`, `kvm_riscv_vcpu_guest_vector_restore`; neighbor headers such as `linux/types.h`, `asm/vector.h`, `asm/kvm_host.h`; type contracts like `struct kvm_cpu_context`, `struct kvm_vcpu`, `struct kvm_one_reg`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ISA_V`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__kvm_riscv_vector_save`, `__kvm_riscv_vector_restore`, `kvm_riscv_vcpu_vector_reset`, `kvm_riscv_vcpu_guest_vector_save`, `kvm_riscv_vcpu_guest_vector_restore`, `kvm_riscv_vcpu_host_vector_save`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
