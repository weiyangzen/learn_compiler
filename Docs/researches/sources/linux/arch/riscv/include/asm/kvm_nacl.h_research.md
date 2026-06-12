# Research: sources/linux/arch/riscv/include/asm/kvm_nacl.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `__kvm_riscv_nacl_hfence`, `__kvm_riscv_nacl_switch_to`, `kvm_riscv_nacl_enable`, `kvm_riscv_nacl_disable`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `__kvm_riscv_nacl_hfence`, `__kvm_riscv_nacl_switch_to`, `kvm_riscv_nacl_enable`, `kvm_riscv_nacl_disable`, `kvm_riscv_nacl_exit`, `kvm_riscv_nacl_init`.
- Important data shapes include structs `struct kvm_vcpu_arch`, `struct kvm_riscv_nacl`.
- Notable macros/constants: `__KVM_NACL_H`, `kvm_riscv_nacl_available`, `kvm_riscv_nacl_sync_csr_available`, `kvm_riscv_nacl_sync_hfence_available`, `kvm_riscv_nacl_sync_sret_available`, `kvm_riscv_nacl_autoswap_csr_available`, `lelong_to_cpu`, `cpu_to_lelong`, `nacl_shmem`, `nacl_scratch_read_long`, `nacl_scratch_write_long`, `nacl_scratch_write_longs`.

## Control Flow
This file exposes behavior through helpers such as `__kvm_riscv_nacl_hfence`, `__kvm_riscv_nacl_switch_to`, `kvm_riscv_nacl_enable`, `kvm_riscv_nacl_disable`, `kvm_riscv_nacl_exit`, `kvm_riscv_nacl_init`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_NACL_H, ifdef  CONFIG_32BIT.

## Dependencies
- Direct includes: `linux/jump_label.h`, `linux/percpu.h`, `asm/byteorder.h`, `asm/csr.h`, `asm/sbi.h`.
- Important build-time gates: `CONFIG_32BIT`.

## Integration Points
Integration happens through callers of `__kvm_riscv_nacl_hfence`, `__kvm_riscv_nacl_switch_to`, `kvm_riscv_nacl_enable`, `kvm_riscv_nacl_disable`, `kvm_riscv_nacl_exit`; neighbor headers such as `linux/jump_label.h`, `linux/percpu.h`, `asm/byteorder.h`, `asm/csr.h`, `asm/sbi.h`; type contracts like `struct kvm_vcpu_arch`, `struct kvm_riscv_nacl`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_32BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `__kvm_riscv_nacl_hfence`, `__kvm_riscv_nacl_switch_to`, `kvm_riscv_nacl_enable`, `kvm_riscv_nacl_disable`, `kvm_riscv_nacl_exit`, `kvm_riscv_nacl_init`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
