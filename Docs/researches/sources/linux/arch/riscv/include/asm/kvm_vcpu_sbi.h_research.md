# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_sbi.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_sbi_forward_handler`, `kvm_riscv_vcpu_sbi_system_reset`, `kvm_riscv_vcpu_sbi_request_reset`, `kvm_riscv_vcpu_sbi_load_reset_state`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_sbi_forward_handler`, `kvm_riscv_vcpu_sbi_system_reset`, `kvm_riscv_vcpu_sbi_request_reset`, `kvm_riscv_vcpu_sbi_load_reset_state`, `kvm_riscv_vcpu_sbi_return`, `kvm_riscv_vcpu_reg_indices_sbi_ext`, `kvm_riscv_vcpu_set_reg_sbi_ext`, `kvm_riscv_vcpu_get_reg_sbi_ext`, `kvm_riscv_vcpu_reg_indices_sbi`, `kvm_riscv_vcpu_set_reg_sbi`.
- Important data shapes include structs `struct kvm_vcpu_sbi_context`, `struct kvm_vcpu_sbi_return`, `struct kvm_cpu_trap`, `struct kvm_vcpu_sbi_extension`, `struct kvm_vcpu`, `struct kvm_run`, `struct kvm_one_reg` and enums `enum kvm_riscv_sbi_ext_status`.
- Notable macros/constants: `__RISCV_KVM_VCPU_SBI_H__`, `KVM_SBI_IMPID`, `KVM_SBI_VERSION_MAJOR`, `KVM_SBI_VERSION_MINOR`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_sbi_forward_handler`, `kvm_riscv_vcpu_sbi_system_reset`, `kvm_riscv_vcpu_sbi_request_reset`, `kvm_riscv_vcpu_sbi_load_reset_state`, `kvm_riscv_vcpu_sbi_return`, `kvm_riscv_vcpu_reg_indices_sbi_ext`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __RISCV_KVM_VCPU_SBI_H__, ifdef  CONFIG_RISCV_SBI_V01, ifdef  CONFIG_RISCV_PMU_SBI.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.
- Important build-time gates: `CONFIG_RISCV_SBI_V01`, `CONFIG_RISCV_PMU_SBI`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_sbi_forward_handler`, `kvm_riscv_vcpu_sbi_system_reset`, `kvm_riscv_vcpu_sbi_request_reset`, `kvm_riscv_vcpu_sbi_load_reset_state`, `kvm_riscv_vcpu_sbi_return`; type contracts like `struct kvm_vcpu_sbi_context`, `struct kvm_vcpu_sbi_return`, `struct kvm_cpu_trap`, `struct kvm_vcpu_sbi_extension`, `struct kvm_vcpu`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_SBI_V01`, `CONFIG_RISCV_PMU_SBI`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_sbi_forward_handler`, `kvm_riscv_vcpu_sbi_system_reset`, `kvm_riscv_vcpu_sbi_request_reset`, `kvm_riscv_vcpu_sbi_load_reset_state`, `kvm_riscv_vcpu_sbi_return`, `kvm_riscv_vcpu_reg_indices_sbi_ext`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
