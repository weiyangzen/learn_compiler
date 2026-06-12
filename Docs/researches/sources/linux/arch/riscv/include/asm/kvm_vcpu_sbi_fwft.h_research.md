# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_sbi_fwft.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `__KVM_VCPU_RISCV_FWFT_H`, `vcpu_to_fwft`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Important data shapes include structs `struct kvm_sbi_fwft_feature`, `struct kvm_sbi_fwft_config`, `struct kvm_sbi_fwft`.
- Notable macros/constants: `__KVM_VCPU_RISCV_FWFT_H`, `vcpu_to_fwft`.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_FWFT_H, ifndef  CONFIG_32BIT.

## Dependencies
- Direct includes: `asm/sbi.h`.
- Important build-time gates: `CONFIG_32BIT`.

## Integration Points
Integration happens through neighbor headers such as `asm/sbi.h`; type contracts like `struct kvm_sbi_fwft_feature`, `struct kvm_sbi_fwft_config`, `struct kvm_sbi_fwft`; macro-based inclusion sites using `__KVM_VCPU_RISCV_FWFT_H`, `vcpu_to_fwft`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_32BIT`, so cross-config architecture builds matter here.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
