# Research: sources/linux/arch/alpha/kernel/perf_event.c

## Purpose
This file implements the Alpha hardware PMU backend for Linux `perf`. It supports EV67-family processors and later compatible variants, translating generic perf events into Alpha PMC programming, scheduling them onto a small number of counters, and servicing overflow interrupts.

## Important APIs/Data Structures
`struct cpu_hw_events` stores per-CPU PMU state: whether counters are enabled, how many events are scheduled, the active `struct perf_event *` array, event type encodings, chosen PMC indices, and precomputed hardware configuration words. `struct alpha_pmu_t` describes the active CPU PMU model, including event maps, counter widths, period limits, constraint checking, and raw-event validation.

The main outward-facing object is `static struct pmu pmu`, whose methods are `alpha_pmu_event_init()`, `alpha_pmu_add()`, `alpha_pmu_del()`, `alpha_pmu_start()`, `alpha_pmu_stop()`, `alpha_pmu_read()`, `alpha_pmu_enable()`, and `alpha_pmu_disable()`.

## Control Flow
Boot-time setup starts in `init_hw_perf_events()`. It checks `supported_cpu()`, installs `alpha_perf_event_irq_handler` into the Alpha perf IRQ hook, selects the EV67 PMU descriptor, and registers the PMU with `perf_pmu_register()`.

When userspace or the kernel opens an event, `alpha_pmu_event_init()` filters unsupported types and forwards real setup to `__hw_perf_event_init()`, which validates the event, maps generic types to Alpha encodings, and checks grouping constraints. `alpha_pmu_add()` inserts the event into the current CPU state and defers hardware reconfiguration until enable/start time. `maybe_change_configuration()` recomputes PMC placement and writes the desired event selection through `wrperfmon()`.

Overflow handling runs in `alpha_perf_event_irq_handler()`. It disables active counters, identifies the overflowing PMC from `la_ptr`, updates software accounting with `alpha_perf_event_update()`, reloads the sampling period via `alpha_perf_event_set_period()`, calls `perf_event_overflow()` if required, and reenables the PMCs.

## Dependencies
This file depends on the generic perf core, the Alpha HWRPB for CPU type detection, low-level `wrperfmon()`/PAL register access, per-CPU storage, IRQ accounting, and Alpha trap/interrupt glue that exposes `perf_irq`.

## Integration Points
It plugs directly into the kernel perf subsystem, shares CPU identity data with Alpha boot code through `hwrpb`, and uses Alpha interrupt dispatch to receive PMC overflow notifications. The implementation assumes EV67-style hardware layout even for compatible later CPUs.

## Risks
The PMU has only a few counters and nontrivial event-placement constraints, so multiplexing and grouped events can fail if constraint logic is wrong. Overflow accounting is delicate because Alpha counters are serviced after wrap rather than via the usual sign-bit model. Any mismatch between CPU detection and the installed PMU description would silently misprogram counters.

## Test/Build Signals
Key build signals are the `early_initcall(init_hw_perf_events)` registration and successful linkage against `wrperfmon`, perf core, and IRQ support. Runtime coverage comes from `perf stat`, sampling overflow interrupts, and `perf_event_print_debug()`, which reads back PMC contents for diagnostics.
