# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_config.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_config_init`, `kvm_riscv_vcpu_config_guest_debug`, `kvm_riscv_vcpu_config_ran_once`, `kvm_riscv_vcpu_config_load`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_config_init`, `kvm_riscv_vcpu_config_guest_debug`, `kvm_riscv_vcpu_config_ran_once`, `kvm_riscv_vcpu_config_load`.
- Important data shapes include structs `struct kvm_vcpu`, `struct kvm_vcpu_config`.
- Notable macros/constants: `__KVM_VCPU_RISCV_CONFIG_H`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_config_init`, `kvm_riscv_vcpu_config_guest_debug`, `kvm_riscv_vcpu_config_ran_once`, `kvm_riscv_vcpu_config_load`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_CONFIG_H.

## Dependencies
- Direct includes: `linux/types.h`.
- Important build-time gates: `CONFIG_H`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_config_init`, `kvm_riscv_vcpu_config_guest_debug`, `kvm_riscv_vcpu_config_ran_once`, `kvm_riscv_vcpu_config_load`; neighbor headers such as `linux/types.h`; type contracts like `struct kvm_vcpu`, `struct kvm_vcpu_config`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_H`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_config_init`, `kvm_riscv_vcpu_config_guest_debug`, `kvm_riscv_vcpu_config_ran_once`, `kvm_riscv_vcpu_config_load`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
