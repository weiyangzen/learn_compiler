# Research: sources/linux/arch/riscv/include/asm/kvm_vcpu_pmu.h

## Purpose
This header provides KVM virtualization support for the RISC-V Linux port, with its visible interface centered on `kvm_riscv_vcpu_pmu_read_legacy`, `kvm_riscv_vcpu_pmu_init`, `kvm_riscv_vcpu_pmu_incr_fw`, `kvm_riscv_vcpu_pmu_deinit`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `kvm_riscv_vcpu_pmu_read_legacy`, `kvm_riscv_vcpu_pmu_init`, `kvm_riscv_vcpu_pmu_incr_fw`, `kvm_riscv_vcpu_pmu_deinit`, `kvm_riscv_vcpu_pmu_reset`, `kvm_riscv_vcpu_pmu_read_hpm`, `kvm_riscv_vcpu_pmu_num_ctrs`, `kvm_riscv_vcpu_pmu_ctr_info`, `kvm_riscv_vcpu_pmu_ctr_start`, `kvm_riscv_vcpu_pmu_ctr_stop`.
- Important data shapes include structs `struct kvm_fw_event`, `struct kvm_pmc`, `struct perf_event`, `struct kvm_vcpu`, `struct kvm_pmu`, `struct riscv_pmu_snapshot_data`, `struct kvm_vcpu_sbi_return`.
- Notable macros/constants: `__KVM_VCPU_RISCV_PMU_H`, `RISCV_KVM_MAX_FW_CTRS`, `RISCV_KVM_MAX_HW_CTRS`, `RISCV_KVM_MAX_COUNTERS`, `vcpu_to_pmu`, `pmu_to_vcpu`, `KVM_RISCV_VCPU_HPMCOUNTER_CSR_FUNCS`.

## Control Flow
This file exposes behavior through helpers such as `kvm_riscv_vcpu_pmu_read_legacy`, `kvm_riscv_vcpu_pmu_init`, `kvm_riscv_vcpu_pmu_incr_fw`, `kvm_riscv_vcpu_pmu_deinit`, `kvm_riscv_vcpu_pmu_reset`, `kvm_riscv_vcpu_pmu_read_hpm`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __KVM_VCPU_RISCV_PMU_H, ifdef  CONFIG_RISCV_PMU_SBI, if  defined(CONFIG_32BIT).

## Dependencies
- Direct includes: `linux/perf/riscv_pmu.h`, `asm/kvm_vcpu_insn.h`, `asm/sbi.h`.
- Important build-time gates: `CONFIG_RISCV_PMU_SBI`, `CONFIG_32BIT`.

## Integration Points
Integration happens through callers of `kvm_riscv_vcpu_pmu_read_legacy`, `kvm_riscv_vcpu_pmu_init`, `kvm_riscv_vcpu_pmu_incr_fw`, `kvm_riscv_vcpu_pmu_deinit`, `kvm_riscv_vcpu_pmu_reset`; neighbor headers such as `linux/perf/riscv_pmu.h`, `asm/kvm_vcpu_insn.h`, `asm/sbi.h`; type contracts like `struct kvm_fw_event`, `struct kvm_pmc`, `struct perf_event`, `struct kvm_vcpu`, `struct kvm_pmu`. In practice this places the file inside the RISC-V KVM virtualization support layer.

## Risks
- Explicit 32-bit versus 64-bit splits create an ABI-width regression risk when types, encodings, or pointer-sized constants change.
- KVM-facing definitions are high risk because they couple guest-visible state, CSR emulation, interrupt delivery, and MMU behavior across many translation units.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_PMU_SBI`, `CONFIG_32BIT`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `kvm_riscv_vcpu_pmu_read_legacy`, `kvm_riscv_vcpu_pmu_init`, `kvm_riscv_vcpu_pmu_incr_fw`, `kvm_riscv_vcpu_pmu_deinit`, `kvm_riscv_vcpu_pmu_reset`, `kvm_riscv_vcpu_pmu_read_hpm`.
- Runtime signal: guest boot, trap handling, interrupt injection, SBI services, and G-stage mapping behavior are the practical integration tests.
