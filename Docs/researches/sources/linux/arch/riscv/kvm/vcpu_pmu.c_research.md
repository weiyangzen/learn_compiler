# Research: sources/linux/arch/riscv/kvm/vcpu_pmu.c

## Purpose
Implements the RISC-V KVM virtual PMU backend. It maps SBI PMU operations onto host perf events, tracks firmware-style counters in software, handles overflow injection, and supports snapshot/event-info shared-memory flows exposed through SBI PMU.

## Important APIs/data structures
- `struct kvm_pmu`, `struct kvm_pmc`, `struct kvm_fw_event`: per-vCPU PMU state, per-counter state, and software firmware counters.
- `kvm_riscv_vcpu_pmu_ctr_cfg_match()`, `..._ctr_start()`, `..._ctr_stop()`, `..._ctr_info()`, `..._num_ctrs()`: primary entry points used by the SBI PMU extension handler.
- `kvm_riscv_vcpu_pmu_read_hpm()`: CSR trap path for guest reads of virtualized counters.
- `kvm_riscv_pmu_overflow()`: perf overflow callback that marks `pmc_overflown` and injects `IRQ_PMU_OVF`.
- `kvm_riscv_vcpu_pmu_snapshot_set_shmem()` and `..._event_info()`: shared-memory helpers for SBI PMU optional features.

## Control flow
- Initialization in `kvm_riscv_vcpu_pmu_init()` first checks host `SSCOFPMF` support, queries host HPM width/count, builds virtual counter descriptors, and marks the PMU usable.
- Counter configuration selects either fixed counters (`cycle`/`instret`) or a free programmable slot, then either creates a host perf event or marks a firmware event active.
- Start/stop paths validate masks, optionally pull/push snapshot state, update local/software values, and enable/disable perf events.
- Guest counter reads either return firmware/software values or accumulate `perf_event_read_value()` into `pmc->counter_val`.
- Deinit/reset release perf events, clear bitmaps, zero firmware events, and tear down snapshot memory.

## Dependencies
- Host perf core via `perf_event_create_kernel_counter()`, `perf_event_enable()/disable()`, and `perf_event_read_value()`.
- RISC-V PMU definitions from `asm/sbi.h`, `linux/perf/riscv_pmu.h`, and KVM RISC-V PMU helpers.
- Guest memory helpers `kvm_vcpu_read_guest()` / `kvm_vcpu_write_guest()` for SBI shared-memory features.

## Integration points
- Called by [`vcpu_sbi_pmu.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/kvm/vcpu_sbi_pmu.c) for SBI PMU ecalls.
- Supplies CSR emulation for HPM reads through `kvm_riscv_vcpu_pmu_read_hpm()`.
- Raises virtual PMU overflow interrupts consumed by the rest of KVM vCPU interrupt handling.

## Risks
- PMU exposure is disabled when host privilege-mode filtering is inadequate; otherwise guests could count host/hypervisor execution.
- Fixed-counter assumptions are architecture-specific and tied to width/layout expectations.
- Snapshot/event-info logic depends on guest-provided GPA alignment and writable mappings; failures degrade to SBI errors.
- Overflow handling intentionally manipulates perf internals to reduce skew, which is fragile if perf semantics change.

## Test/build signals
- Build participation is indirect through the RISC-V KVM object set; this file has no local `#ifdef` wrapper beyond feature checks.
- Runtime signals include successful SBI PMU probing, counter start/stop semantics, overflow interrupt delivery, and guest-visible snapshot shared memory behavior.
