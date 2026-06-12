# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_insn.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_wfi`, `kvm_riscv_vcpu_csr_return`, `kvm_riscv_vcpu_virtual_insn`, `kvm_riscv_vcpu_mmio_load`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_wfi`, `kvm_riscv_vcpu_csr_return`, `kvm_riscv_vcpu_virtual_insn`, `kvm_riscv_vcpu_mmio_load`, `kvm_riscv_vcpu_mmio_store`, `kvm_riscv_vcpu_mmio_return`.
- Important data shapes include structs `struct kvm_vcpu`, `struct kvm_run`, `struct kvm_cpu_trap`, `struct kvm_mmio_decode`, `struct kvm_csr_decode` and enums `enum kvm_insn_return`.
- Notable macros/constants: `__KVM_VCPU_RISCV_INSN_H`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_wfi`, `kvm_riscv_vcpu_csr_return`, `kvm_riscv_vcpu_virtual_insn`, `kvm_riscv_vcpu_mmio_load`, `kvm_riscv_vcpu_mmio_store`, `kvm_riscv_vcpu_mmio_return`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_INSN_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_wfi`, `kvm_riscv_vcpu_csr_return`, `kvm_riscv_vcpu_virtual_insn`, `kvm_riscv_vcpu_mmio_load`, `kvm_riscv_vcpu_mmio_store`; type contracts like `struct kvm_vcpu`, `struct kvm_run`, `struct kvm_cpu_trap`, `struct kvm_mmio_decode`, `struct kvm_csr_decode`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_wfi`, `kvm_riscv_vcpu_csr_return`, `kvm_riscv_vcpu_virtual_insn`, `kvm_riscv_vcpu_mmio_load`, `kvm_riscv_vcpu_mmio_store`, `kvm_riscv_vcpu_mmio_return`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
