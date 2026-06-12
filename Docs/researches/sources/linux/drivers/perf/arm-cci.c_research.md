# Research: sources/linux/drivers/perf/arm-cci.c

## Purpose
This file implements perf PMU support for Arm CCI-400, CCI-500, and CCI-550 coherent interconnects. It handles model-specific event validation, counter allocation, MMIO counter programming, overflow interrupts, CPU hotplug migration, and perf event source registration.

## Important APIs/Data Structures
- `struct cci_pmu_model` describes model name, fixed/program counter counts, counter stride, sysfs attributes, event ranges, validation, allocation, and counter-write quirks.
- `struct cci_pmu` stores MMIO bases, IRQ list, selected CPU, model, active events, reservation mutex, and `struct cci_pmu_hw_events`.
- CCI-400 supports a fixed cycle counter plus programmable counters; CCI-5xx supports eight independent counters and special write sequencing.
- Perf callbacks include PMU enable/disable, event init, add, del, start, stop, and read.
- OF compatibles cover `arm,cci-400-pmu`, revision-specific CCI-400, CCI-500, and CCI-550.

## Control Flow
Probe allocates model-specific state, maps the PMU resource, collects one IRQ per counter while deduplicating shared IRQs, initializes locks and active-event tracking, registers CPU hotplug migration, and registers the perf PMU. Event init rejects sampling and per-task modes, pins events to the selected CPU, lazily requests IRQs when the first active event appears, validates event encodings, and validates groups with a fake allocation mask. Starting an event sets the event selector unless the counter is fixed, programs a half-range period, enables the counter, and defers counter writes until global PMU enable synchronization. IRQ handling disables the PMU, walks counters, acknowledges overflow flags, updates counts, resets periods, and reenables with synchronization.

## Dependencies
The driver depends on platform MMIO and IRQ resources, CCI platform access helpers, perf PMU APIs, raw spinlocks, CPU hotplug APIs, and device tree model data. CCI-400 deprecated probing can require secure CCI register access.

## Integration Points
Perf sysfs exposes model-specific `events`, `format`, and `cpumask` groups. The driver is selected by perf Kconfig symbols `ARM_CCI_PMU`, `ARM_CCI400_PMU`, and `ARM_CCI5xx_PMU`. The global `g_cci_pmu` reflects that the driver manages a single CCI PMU instance for hotplug migration.

## Risks
The CCI-5xx counter write workaround is complex because counters may be clock gated unless global and local enable sequencing is followed. Event validation differs across CCI-400 revisions and CCI-500/550 master-port ranges. IRQ count must match supported hardware counters even when IRQ lines are shared. Active-event reference counting controls IRQ request/free lifetime and must remain balanced on init failures.

## Test/Build Signals
Build coverage should include CCI-400 and CCI-5xx Kconfig combinations. Runtime signals include correct model detection from compatible or revision probing, sysfs event availability, successful IRQ request only when events are active, overflow-driven count increments, group validation failures for oversubscribed counters, and context migration when the selected CPU is offlined.
