# Research: sources/linux/arch/sh/kernel/cpu/sh4/perf_event.c

## Purpose
This file registers the SH7750-family PMU backend for Linux perf, providing event maps and raw counter control for CPUs that advertise hardware performance counters.

## Important APIs/data structures
- `sh7750_general_events` and `sh7750_cache_events`: event-code lookup tables.
- `sh7750_event_map()`: translates perf event indices to hardware encodings.
- `sh7750_pmu_read()`: reads a 48-bit counter from the paired PMCTR registers.
- `sh7750_pmu_disable()`, `sh7750_pmu_enable()`, `sh7750_pmu_disable_all()`, `sh7750_pmu_enable_all()`: counter-control callbacks.
- `sh7750_pmu`: populated `struct sh_pmu` descriptor registered with `register_sh_pmu()`.

## Control flow
- Perf initialization calls `sh7750_pmu_init()` during early init.
- The init path checks `boot_cpu_data.flags & CPU_HAS_PERF_COUNTER`; if absent, it returns `-ENODEV`.
- If supported, it registers `sh7750_pmu` with the SH perf core.
- At runtime the perf core uses the callback table to map events, read counters, and toggle individual or global PMU collection.

## Dependencies
- SH PMU core interfaces and PMU register macros.
- Accurate `boot_cpu_data` feature flags from probe code.
- Hardware support on SH7750/SH7750S/SH7091-class CPUs selected by the makefile.

## Integration points
- Depends on `probe.c` populating `CPU_HAS_PERF_COUNTER` correctly.
- Perf userspace accesses this backend through the generic Linux perf subsystem.
- Counter-control callbacks manipulate hardware directly and must match the PMU core's expectations.

## Risks
- Wrong event tables or register programming produce misleading profiling data rather than obvious crashes.
- The backend is gated only by a feature flag; mis-probed CPUs could expose a broken PMU driver.
- Counter width and control-bit handling are hardware-specific and easy to get subtly wrong.

## Test/build signals
- Build signal is successful compilation only when both SH-4 subtype support and `CONFIG_PERF_EVENTS` are enabled.
- Runtime validation requires perf event enumeration and counting on supported hardware.
- Suspiciously flat or impossible counter values are the main regression signal.

