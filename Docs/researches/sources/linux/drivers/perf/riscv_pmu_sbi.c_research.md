# Research: sources/linux/drivers/perf/riscv_pmu_sbi.c

## Purpose

This file implements the RISC-V SBI PMU backend. It maps Linux perf hardware, cache, raw, firmware, and platform firmware events to SBI event encodings, allocates SBI counters, handles overflow interrupts, supports optional SBI v2 snapshot shared memory, controls userspace counter access, and registers the main RISC-V `cpu` PMU when the SBI PMU extension is present.

## Important APIs/Data Structures

- `pmu_hw_event_map` and `pmu_cache_event_map` translate perf event IDs into SBI PMU event indices.
- `pmu_ctr_list` caches `union sbi_pmu_ctr_info` for each logical counter, while `cmask` records available counters.
- `pmu_sbi_ctr_get_idx()`, `pmu_sbi_ctr_start()`, `pmu_sbi_ctr_stop()`, and `pmu_sbi_ctr_read()` are the backend callback set consumed by `riscv_pmu.c`.
- `struct riscv_pmu_snapshot_data` pages are allocated per CPU and used when the SBI snapshot extension is available.
- Sysfs format attributes expose `event` and `firmware`; the sysctl `kernel/perf_user_access` controls userspace direct read policy.

## Control Flow

- `pmu_sbi_devinit()` checks SBI version and PMU extension availability, records SBI v2/v3 support, installs CPU hotplug callbacks, registers a platform driver/device, and tells the legacy PMU to skip initialization.
- `pmu_sbi_device_probe()` allocates the common PMU, queries counter count and counter info, sets up overflow IRQs if supported, fills backend callbacks, registers CPU PM hooks, registers the perf PMU, optionally enables snapshot shared memory, registers sysctl state, and schedules standard-event validation.
- Event mapping runs through `pmu_sbi_event_map()`, which waits for standard event validation and calls `riscv_pmu_get_event_info()`.
- Event add requests a matching counter from firmware via `SBI_EXT_PMU_COUNTER_CFG_MATCH`, marks the counter used in per-CPU hardware or firmware bitmaps, and later starts it with `SBI_EXT_PMU_COUNTER_START`.
- Overflow handling stops active hardware counters, reads overflow state from snapshot memory or `scountovf`, clears pending interrupt state, updates sampling events, reprograms periods, and restarts counters.

## Dependencies

- The common RISC-V PMU framework, RISC-V CSR access, SBI PMU extension calls, static branches, per-CPU IRQs, IRQ domains, CPU hotplug, CPU PM notifiers, workqueues, sysctl, and sched clock accounting.
- Architecture alternatives cover standard `sscofpmf`, T-Head errata counters, and Andes custom PMU overflow registers.
- SBI specification behavior gates features: v0.3 for baseline PMU, v2.0 for snapshot, and v3.0 for event info and raw event mask rules.

## Integration Points

- Exports `riscv_pmu_get_event_info()` and `riscv_pmu_get_hpm_info()` for other kernel code needing PMU capability information.
- Registers as the `cpu` perf PMU and supplies format attributes for perf userspace.
- CPU hotplug starts from a known counter state, configures `SCOUNTEREN`, enables per-CPU IRQs, and sets up snapshot shared memory per CPU.
- Sysctl changes update counter-access CSRs across CPUs.

## Risks

- SBI calls are firmware contracts; incorrect error mapping, unsupported event detection, or counter info assumptions can hide valid counters or expose invalid ones.
- Direct userspace access must coordinate `SCOUNTEREN`, mmap state, and sysctl policy to avoid races or excessive exposure.
- Overflow handling is subtle because firmware counters do not support overflow, hardware counters can be snapshot or CSR based, and pending interrupt bits must be cleared after stopping counters.
- Snapshot memory is optional but globalized through a static key; heterogeneous snapshot support across CPUs is not handled.
- Raw event encodings differ between SBI versions, making version checks part of ABI correctness.

## Test/Build Signals

- Build signal requires RISC-V SBI, IRQ domain, CPU PM optional paths, and vendor alternative headers to compile together.
- Runtime signal includes logs for SBI PMU availability, firmware/hardware counter counts, optional snapshot detection, and registered `cpu` PMU.
- Perf tests should cover hardware events, cache events, raw hardware events, firmware events, sampling overflow, and mmap direct counter reads under all sysctl modes.
- CPU hotplug and suspend/resume testing should confirm counters stop, restore, and keep monotonic counts.
