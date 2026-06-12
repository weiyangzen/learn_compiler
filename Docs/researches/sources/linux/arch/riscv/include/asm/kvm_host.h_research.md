# Research: sources/linux/arch/riscv/include/asm/kvm_host.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_arch_pmi_in_guest`, `kvm_arch_vcpu_blocking`, `kvm_arch_vcpu_unblocking`, `kvm_riscv_setup_default_irq_routing`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_arch_pmi_in_guest`, `kvm_arch_vcpu_blocking`, `kvm_arch_vcpu_unblocking`, `kvm_riscv_setup_default_irq_routing`, `__kvm_riscv_unpriv_trap`, `kvm_riscv_vcpu_unpriv_read`, `kvm_riscv_vcpu_trap_redirect`, `kvm_riscv_vcpu_exit`, `__kvm_riscv_switch_to`, `kvm_riscv_vcpu_setup_isa`.
- Important data shapes include structs `struct kvm_vm_stat`, `struct kvm_vm_stat_generic`, `struct kvm_vcpu_stat`, `struct kvm_vcpu_stat_generic`, `struct kvm_arch_memory_slot`, `struct kvm_arch`, `struct kvm_vmid`, `struct kvm_guest_timer`.
- Notable macros/constants: `__RISCV_KVM_HOST_H__`, `KVM_MAX_VCPUS`, `KVM_HALT_POLL_NS_DEFAULT`, `KVM_VCPU_MAX_FEATURES`, `KVM_IRQCHIP_NUM_PINS`, `KVM_REQ_SLEEP`, `KVM_REQ_VCPU_RESET`, `KVM_REQ_UPDATE_HGATP`, `KVM_REQ_FENCE_I`, `KVM_REQ_HFENCE_VVMA_ALL`, `KVM_REQ_HFENCE`, `KVM_REQ_STEAL_UPDATE`.

## Control Flow
This file exposes behavior through helpers such as `kvm_arch_pmi_in_guest`, `kvm_arch_vcpu_blocking`, `kvm_arch_vcpu_unblocking`, `kvm_riscv_setup_default_irq_routing`, `__kvm_riscv_unpriv_trap`, `kvm_riscv_vcpu_unpriv_read`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_HOST_H__.

## Dependencies
- Direct includes: `linux/types.h`, `linux/kvm.h`, `linux/kvm_types.h`, `linux/spinlock.h`, `asm/hwcap.h`, `asm/kvm_aia.h`, `asm/ptrace.h`, `asm/kvm_tlb.h`, `asm/kvm_vmid.h`, `asm/kvm_vcpu_config.h`.

## Integration Points
Integration happens through callers of `kvm_arch_pmi_in_guest`, `kvm_arch_vcpu_blocking`, `kvm_arch_vcpu_unblocking`, `kvm_riscv_setup_default_irq_routing`, `__kvm_riscv_unpriv_trap`; neighbor headers such as `linux/types.h`, `linux/kvm.h`, `linux/kvm_types.h`, `linux/spinlock.h`, `asm/hwcap.h`; type contracts like `struct kvm_vm_stat`, `struct kvm_vm_stat_generic`, `struct kvm_vcpu_stat`, `struct kvm_vcpu_stat_generic`, `struct kvm_arch_memory_slot`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `kvm_arch_pmi_in_guest`, `kvm_arch_vcpu_blocking`, `kvm_arch_vcpu_unblocking`, `kvm_riscv_setup_default_irq_routing`, `__kvm_riscv_unpriv_trap`, `kvm_riscv_vcpu_unpriv_read`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
