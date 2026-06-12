# Research: sources/linux/arch/riscv/include/asm/kvm_isa.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_base2isa_ext`, `__kvm_riscv_isa_check_host`, `kvm_riscv_isa_enable_allowed`, `kvm_riscv_isa_disable_allowed`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_base2isa_ext`, `__kvm_riscv_isa_check_host`, `kvm_riscv_isa_enable_allowed`, `kvm_riscv_isa_disable_allowed`.
- Notable macros/constants: `__KVM_RISCV_ISA_H`, `kvm_riscv_isa_check_host`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_base2isa_ext`, `__kvm_riscv_isa_check_host`, `kvm_riscv_isa_enable_allowed`, `kvm_riscv_isa_disable_allowed`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_RISCV_ISA_H.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Integration happens through callers of `kvm_riscv_base2isa_ext`, `__kvm_riscv_isa_check_host`, `kvm_riscv_isa_enable_allowed`, `kvm_riscv_isa_disable_allowed`; neighbor headers such as `linux/types.h`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_base2isa_ext`, `__kvm_riscv_isa_check_host`, `kvm_riscv_isa_enable_allowed`, `kvm_riscv_isa_disable_allowed`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
