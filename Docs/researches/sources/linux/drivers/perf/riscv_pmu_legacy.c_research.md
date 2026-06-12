# Research: sources/linux/drivers/perf/riscv_pmu_legacy.c

## Purpose

This file implements the fallback RISC-V PMU backend for systems without the SBI PMU extension. It exposes only the architectural `cycle` and `instret` counters through the common RISC-V PMU framework and does not support real counter start/stop, overflow interrupts, filtering, or broad event selection.

## Important APIs/Data Structures

- `pmu_legacy_ctr_get_idx()` maps `PERF_COUNT_HW_CPU_CYCLES` to counter 0 and `PERF_COUNT_HW_INSTRUCTIONS` to counter 2.
- `pmu_legacy_read_ctr()` reads `CSR_CYCLE` or `CSR_INSTRET`, adding high CSR reads on 32-bit builds.
- `pmu_legacy_init()` fills the common `struct riscv_pmu` callback table and sets `PERF_PMU_CAP_NO_INTERRUPT` and `PERF_PMU_CAP_NO_EXCLUDE`.
- `riscv_pmu_legacy_skip_init()` lets the SBI backend suppress legacy initialization when SBI PMU is available.

## Control Flow

- `riscv_pmu_legacy_devinit()` runs at `late_initcall`, unless `pmu_init_done` was set by the SBI backend.
- It registers a tiny platform driver and a synthetic platform device named `RISCV_PMU_LEGACY_PDEV_NAME`.
- `pmu_legacy_device_probe()` allocates the common RISC-V PMU and calls `pmu_legacy_init()`.
- Starting an event only snapshots the current CSR into `prev_count`; hardware counters keep running globally.
- Event mmap/unmap toggles `PERF_EVENT_FLAG_USER_READ_CNT` for the two supported events.

## Dependencies

- The common RISC-V PMU framework from `riscv_pmu.c`.
- RISC-V CSR definitions and `riscv_pmu_ctr_read_csr()`.
- Platform device registration and perf PMU registration.

## Integration Points

- Registers as the perf `cpu` PMU with raw type fallback only when SBI did not claim the PMU path.
- Supplies `csr_index` so the common user-page code can expose direct reads for `cycle` and `instret`.
- Shares event update, add/delete, and user-page handling with the common RISC-V PMU callbacks.

## Risks

- The backend cannot stop or program counters, so it is unsuitable for precise measurement, filtering, or sampling.
- Only two hardware events are supported; other hardware, cache, or raw events correctly return `-ENOENT`.
- Because counters are always running, `ctr_start()` must seed `prev_count` carefully to avoid including pre-event counts.
- The legacy path is intentionally superseded by SBI; double registration would be avoided only if `riscv_pmu_legacy_skip_init()` is called early enough.

## Test/Build Signals

- Build signal is successful RISC-V perf compilation without requiring SBI PMU support at runtime.
- Runtime signal is the log line indicating the legacy PMU implementation is available and a registered `cpu` PMU.
- `perf stat -e cycles,instructions` should work, while unsupported events should fail cleanly.
- Sampling and exclude filters should be absent because the PMU advertises no interrupt and no exclude capability.
