# Research: sources/linux/arch/powerpc/perf/core-fsl-emb.c

## Purpose
Implements the shared perf PMU runtime for Freescale embedded PowerPC processors. It handles PMC/PMLC register access, event validation, counter allocation, interrupt-driven sampling, PMU reservation, and registration of SoC-specific embedded PMU descriptions.

## Important APIs/data structures
- `struct cpu_hw_events`: per-CPU event slots, disable state, and PMC-enable tracking.
- Low-level register helpers: `read_pmc()`, `write_pmc()`, `write_pmlca()`, `write_pmlcb()`.
- PMU callbacks: `fsl_emb_pmu_event_init()`, `fsl_emb_pmu_add()`, `fsl_emb_pmu_del()`, `fsl_emb_pmu_start()`, `fsl_emb_pmu_stop()`, `fsl_emb_pmu_read()`.
- Sampling helpers: `record_and_restart()` and `perf_event_interrupt()`.
- Registration API: `register_fsl_emb_pmu(struct fsl_emb_pmu *pmu)`.
- Global PMU reservation state: `num_events` and `pmc_reserve_mutex`.

## Control flow
- SoC-family PMU files register a `struct fsl_emb_pmu` descriptor through `register_fsl_emb_pmu()`.
- Event initialization translates generic/cache/raw requests into embedded PMU encodings, checks counter restrictions, sets privilege filtering bits in `config_base`, initializes period tracking, and reserves PMC hardware on first use.
- Add chooses a free counter, preferring unrestricted counters to preserve restricted ones, then programs PMC, PMLCB, and PMLCA state.
- Disable freezes all counters so add/remove operations are race-free; enable unfreezes and enables PMU interrupts when events are present.
- Reads update `event->count` and `period_left`; overflow interrupts call `record_and_restart()` to reload counters and emit perf samples.
- Deletion stops counting, clears register state, drops the event slot, and eventual destroy releases global PMC hardware when the last event disappears.

## Dependencies
- Depends on an external `struct fsl_emb_pmu` descriptor supplying event translation, counter counts, and generic/cache mapping tables.
- Uses Freescale embedded PMU register definitions from `reg_fsl_emb.h` and common PMC reservation helpers `reserve_pmc_hardware()` / `release_pmc_hardware()`.
- Integrates with perf core for userpage updates, overflow delivery, and PMU registration.

## Integration points
- Acts as the common runtime for `e500-pmu.c` and `e6500-pmu.c`.
- Registers the embedded PMU as perf’s `"cpu"` PMU and installs CPU hotplug prepare hooks.
- Event encoding relies on PMLCA/PMLCB formats expected by Freescale embedded PMU hardware.

## Risks
- Restricted-counter handling is only partially optimized; the file even notes a TODO about migrating events after deletions.
- Counter width is 32 bits, so wraparound handling and reload arithmetic are critical.
- Reservation and interrupt handling are global resources; bugs can strand PMU hardware reserved or deliver stale interrupts.

## Test/build signals
- Built only when Freescale embedded perf support is enabled.
- `register_fsl_emb_pmu()` is an explicit extension point, showing model files are thin descriptors layered on this shared runtime.
- Sampling support is real, not counting-only, because the interrupt path reloads counters and calls `perf_event_overflow()`.
