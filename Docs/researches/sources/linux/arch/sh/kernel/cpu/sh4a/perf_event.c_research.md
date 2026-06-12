# Research: sources/linux/arch/sh/kernel/cpu/sh4a/perf_event.c

## Purpose
Implements hardware perf-event support for SH-4A performance counters. The file defines event encoding tables, low-level PMU register programming, counter enable/disable routines, and early registration of a `sh_pmu` instance.

## Important APIs/Data Structures
- `PPC_CCBR(idx)`, `PPC_PMCTR(idx)`, and `PPC_PMCAT` are the MMIO register addresses for per-counter control, count, and aggregate status.
- `sh4a_general_events[]` maps generic `PERF_COUNT_HW_*` events onto SH-4A raw codes.
- `sh4a_cache_events[][][]` maps cache/TLB perf abstractions onto raw event encodings or `-1` for unsupported cases.
- `sh4a_pmu_read()`, `sh4a_pmu_disable()`, `sh4a_pmu_enable()`, `sh4a_pmu_disable_all()`, and `sh4a_pmu_enable_all()` form the hardware backend of `struct sh_pmu sh4a_pmu`.

## Control Flow
`early_initcall(sh4a_pmu_init)` runs during early boot, first checking `boot_cpu_data.flags & CPU_HAS_PERF_COUNTER`. If counters exist, it registers `sh4a_pmu` with the SH perf core. At runtime the generic perf layer uses the exported callbacks to map events, read counters, clear overflow/status bits in `PPC_PMCAT`, program `PPC_CCBR(idx)` with the selected event code, and toggle counting globally or per-counter.

## Dependencies
Relies on the SH architecture perf glue via `struct sh_pmu` and `register_sh_pmu()`, generic perf interfaces from `<linux/perf_event.h>`, and CPU feature flags from `<asm/processor.h>`. For SH-X3 builds it switches to an alternate `PPC_PMCAT` address based on `CONFIG_CPU_SHX3`.

## Integration Points
Integrates directly with the perf subsystem, exposing generic hardware events and cache-event triples to user space. The early feature check means systems without `CPU_HAS_PERF_COUNTER` fall back to software events only.

## Risks
The file documents that SH-X3 PMCAT placement was inferred rather than formally documented, which makes the SH-X3 path a hardware-revision risk. Only two counters are exposed (`num_events = 2`), unsupported event types are encoded as `-1`, and the raw-event mask is only `0x3ff`, so users can request configurations the PMU cannot satisfy cleanly.

## Test/Build Signals
Build signal is successful compilation under SH4A perf support. Runtime signals are `register_sh_pmu()` succeeding on CPUs with `CPU_HAS_PERF_COUNTER`, `perf list` exposing SH4A events, and basic counting working without counters sticking enabled or failing to clear.
