# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_timer.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_timer_next_event`, `kvm_riscv_vcpu_get_reg_timer`, `kvm_riscv_vcpu_set_reg_timer`, `kvm_riscv_vcpu_timer_init`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_timer_next_event`, `kvm_riscv_vcpu_get_reg_timer`, `kvm_riscv_vcpu_set_reg_timer`, `kvm_riscv_vcpu_timer_init`, `kvm_riscv_vcpu_timer_deinit`, `kvm_riscv_vcpu_timer_reset`, `kvm_riscv_vcpu_timer_restore`, `kvm_riscv_guest_timer_init`, `kvm_riscv_vcpu_timer_sync`, `kvm_riscv_vcpu_timer_save`.
- Important data shapes include structs `struct kvm_guest_timer`, `struct kvm_vcpu_timer`, `struct hrtimer`, `struct kvm_vcpu`, `struct kvm_one_reg`, `struct kvm`.
- Notable macros/constants: `__KVM_VCPU_RISCV_TIMER_H`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_timer_next_event`, `kvm_riscv_vcpu_get_reg_timer`, `kvm_riscv_vcpu_set_reg_timer`, `kvm_riscv_vcpu_timer_init`, `kvm_riscv_vcpu_timer_deinit`, `kvm_riscv_vcpu_timer_reset`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_TIMER_H.

## Dependencies
- Direct includes: `linux/hrtimer.h`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_timer_next_event`, `kvm_riscv_vcpu_get_reg_timer`, `kvm_riscv_vcpu_set_reg_timer`, `kvm_riscv_vcpu_timer_init`, `kvm_riscv_vcpu_timer_deinit`; neighbor headers such as `linux/hrtimer.h`; type contracts like `struct kvm_guest_timer`, `struct kvm_vcpu_timer`, `struct hrtimer`, `struct kvm_vcpu`, `struct kvm_one_reg`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_timer_next_event`, `kvm_riscv_vcpu_get_reg_timer`, `kvm_riscv_vcpu_set_reg_timer`, `kvm_riscv_vcpu_timer_init`, `kvm_riscv_vcpu_timer_deinit`, `kvm_riscv_vcpu_timer_reset`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
