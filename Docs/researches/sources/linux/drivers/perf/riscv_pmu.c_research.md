# Research: sources/linux/drivers/perf/riscv_pmu.c

## Purpose

This file provides the common RISC-V perf PMU framework used by both the legacy CSR-only PMU and the SBI PMU implementation. It owns generic perf callbacks, counter update arithmetic, period programming, event add/delete/start/stop handling, user-page metadata, and CSR counter reads.

## Important APIs/Data Structures

- `riscv_pmu_alloc()` allocates `struct riscv_pmu`, per-CPU `struct cpu_hw_events`, and initializes the common `struct pmu` callback table.
- `riscv_pmu_event_update()`, `riscv_pmu_event_set_period()`, `riscv_pmu_start()`, and `riscv_pmu_stop()` are the shared counter lifecycle helpers.
- `riscv_pmu_ctr_read_csr()` validates and reads counter CSRs via generated switch cases, covering `cycle`, `instret`, and HPM counter ranges.
- `arch_perf_update_userpage()` populates mmap user-page timing and optional direct counter-read capabilities.

## Control Flow

- A concrete backend allocates the common PMU with `riscv_pmu_alloc()`, fills callback hooks such as `event_map`, `ctr_get_idx`, `ctr_read`, `ctr_start`, and `ctr_stop`, then registers the PMU.
- `riscv_pmu_event_init()` maps a perf event to a backend event code, initializes `hw_perf_event`, lets the backend apply event flags, and sets default non-sampling periods.
- `riscv_pmu_add()` asks the backend for a counter index, stores the event in this CPU's event table, and optionally starts it.
- `riscv_pmu_del()` stops, resets firmware mapping when supported, clears backend allocation state, updates the user page, and resets `hwc->idx`.
- Reads and stops call `riscv_pmu_event_update()` to compute wrap-safe deltas using the backend-reported counter width mask.

## Dependencies

- Shared RISC-V PMU declarations from `<linux/perf/riscv_pmu.h>`.
- RISC-V CSR and SBI definitions from architecture headers.
- Perf core, per-CPU allocation, sched clock, cpumask, SMP, and IRQ headers.

## Integration Points

- `arch_perf_update_userpage()` is called by perf core to expose direct userspace reads and timing conversion data.
- Backend files `riscv_pmu_legacy.c` and `riscv_pmu_sbi.c` plug into the callback slots allocated here.
- Direct userspace counter reads depend on backend `event_mapped`, `event_unmapped`, `csr_index`, and `ctr_get_width` hooks.

## Risks

- Counter width varies by implementation; using the wrong mask corrupts wrap handling and period calculations.
- `hwc->idx == -1` is a valid initialization state and must not be treated as a usable counter.
- Direct userspace access is security-sensitive because `cap_user_rdpmc` depends on event type, backend flags, and counter assignment.
- Backends with no interrupt support still use common period accounting, so sampling support must be correctly advertised or disabled by capabilities.

## Test/Build Signals

- Build signal is successful compilation of RISC-V perf support with the shared header and backend implementations.
- Runtime signal is registration of the `cpu` PMU by either SBI or legacy backend.
- Perf tests should cover hardware events, raw events, mmap direct read behavior, and event add/delete on different CPUs.
- Wrap behavior can be validated by running long `perf stat` sessions and checking monotonic counts across counter rollovers.
