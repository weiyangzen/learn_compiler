# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_fp.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_fp_reset`, `kvm_riscv_vcpu_guest_fp_save`, `kvm_riscv_vcpu_guest_fp_restore`, `kvm_riscv_vcpu_host_fp_save`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_fp_reset`, `kvm_riscv_vcpu_guest_fp_save`, `kvm_riscv_vcpu_guest_fp_restore`, `kvm_riscv_vcpu_host_fp_save`, `kvm_riscv_vcpu_host_fp_restore`, `__kvm_riscv_fp_f_save`, `__kvm_riscv_fp_f_restore`, `__kvm_riscv_fp_d_save`, `__kvm_riscv_fp_d_restore`, `kvm_riscv_vcpu_get_reg_fp`.
- Important data shapes include structs `struct kvm_cpu_context`, `struct kvm_vcpu`, `struct kvm_one_reg`.
- Notable macros/constants: `__KVM_VCPU_RISCV_FP_H`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_fp_reset`, `kvm_riscv_vcpu_guest_fp_save`, `kvm_riscv_vcpu_guest_fp_restore`, `kvm_riscv_vcpu_host_fp_save`, `kvm_riscv_vcpu_host_fp_restore`, `__kvm_riscv_fp_f_save`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_FP_H, ifdef  CONFIG_FPU.

## Dependencies
- Direct includes: `linux/types.h`.
- Important build-time gates: `CONFIG_FPU`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_fp_reset`, `kvm_riscv_vcpu_guest_fp_save`, `kvm_riscv_vcpu_guest_fp_restore`, `kvm_riscv_vcpu_host_fp_save`, `kvm_riscv_vcpu_host_fp_restore`; neighbor headers such as `linux/types.h`; type contracts like `struct kvm_cpu_context`, `struct kvm_vcpu`, `struct kvm_one_reg`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_FPU`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_fp_reset`, `kvm_riscv_vcpu_guest_fp_save`, `kvm_riscv_vcpu_guest_fp_restore`, `kvm_riscv_vcpu_host_fp_save`, `kvm_riscv_vcpu_host_fp_restore`, `__kvm_riscv_fp_f_save`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
