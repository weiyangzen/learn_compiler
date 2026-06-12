# Research: sources/linux/arch/sh/kernel/perf_event.c

## Purpose
Architecture PMU driver for SH hardware performance counters.

## Important APIs/Data Structures
- Key functions: `reserve_pmc_hardware()`, `release_pmc_hardware()`, `sh_pmu_initialized()`, `hw_perf_event_destroy()`, `hw_perf_cache_event()`, `__hw_perf_event_init()`, `sh_perf_event_update()`, `sh_pmu_stop()`

## Control Flow
Initialization validates event attributes and reserves PMU hardware. Per-event add/start/stop/read/delete operations manage per-CPU slot tables, program hardware counters, and update software-visible counts. register_sh_pmu() publishes the PMU to perf with PERF_TYPE_RAW, while CPU-prepare logic clears per-CPU state before use.

## Dependencies
- Included headers indicate dependencies on `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `linux/irq.h`, `linux/perf_event.h`, `linux/export.h`, `asm/processor.h`.

## Integration Points
Connects the generic perf core to SH hardware counters and, for breakpoint-like events, to the shared hardware-debug ecosystem. The per-CPU cpu_hw_events structure is the central data container tying active perf_event objects to physical PMC slots.

## Risks
PMU state is per-CPU and interrupt-driven, so bookkeeping or stop/start bugs produce wrong counts or use-after-free on active events. The hardware reservation path also has to prevent multiple users from programming the counters concurrently.

## Test/Build Signals
- Build signals include successful perf_pmu_register() linkage and CPU prepare logic. Runtime signals are countable raw events, correct userpage updates, and stable add/remove/start/stop behavior across CPUs.
