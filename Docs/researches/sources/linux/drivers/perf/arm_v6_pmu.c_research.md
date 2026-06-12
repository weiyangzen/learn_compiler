# Research: sources/linux/drivers/perf/arm_v6_pmu.c

## Purpose
This file implements the ARMv6 CPU PMU driver for ARM1136 and ARM1176 cores. It maps perf events to ARMv6 event encodings, programs CP15 PMCR and counter registers, handles counter overflows, allocates the cycle counter and two programmable counters, and registers a device-tree platform driver through the common ARM PMU platform helper.

## Important APIs/Data Structures
The main hardware data are `enum armv6_perf_types` event encodings and `enum armv6_counters`, with one cycle counter plus `ARMV6_COUNTER0` and `ARMV6_COUNTER1`. `armv6_perf_map` and `armv6_perf_cache_map` translate generic perf hardware/cache events. The driver installs callbacks through `armv6pmu_init`, including `armv6pmu_handle_irq`, `armv6pmu_enable_event`, `armv6pmu_disable_event`, `armv6pmu_read_counter`, `armv6pmu_write_counter`, `armv6pmu_get_event_idx`, `armv6pmu_clear_event_idx`, `armv6pmu_start`, `armv6pmu_stop`, and `armv6_map_event`.

## Control Flow
Device-tree probe calls `arm_pmu_device_probe` with compatibles for `arm,arm1176-pmu` and `arm,arm1136-pmu`. The matching init function calls `armv6pmu_init`, names the PMU, and marks all three counters present.

Event mapping uses the common `armpmu_map_event` helper with an 8-bit raw event mask. Counter allocation places CPU cycle events only in the dedicated cycle counter and places all other events in counter1 first, then counter0. Enable programs the PMCR event-select field and interrupt-enable bit for the selected programmable counter, or only enables cycle counter interrupt reporting for the cycle counter. Disable clears interrupt enable and, for programmable counters, switches the event selector to `ARMV6_PERFCTR_NOP` so the counter effectively stops.

Overflow handling reads PMCR, writes it back to clear overflow flags, checks each active counter for overflow, updates counts, reloads the period, signals perf overflow, and runs pending irq work. PMU start and stop set or clear the global PMCR enable bit.

## Dependencies
The file depends on CP15 ARMv6 performance monitor registers, common ARM PMU perf helpers, device-tree platform probing, IRQ register access for overflow samples, and perf sample/overflow APIs. It is a 32-bit ARM legacy PMU driver.

## Integration Points
`arm_pmu_platform.c` handles IRQ parsing, allocation, and registration. The common ARM PMU core handles perf callback glue, period accounting, CPU hotplug, and power management. Device-tree compatible strings select between the ARM1136 and ARM1176 PMU names while sharing identical operational callbacks.

## Risks
ARMv6 counters cannot be individually enabled or disabled, so programmable counters are disabled by selecting an external event signal expected not to increment; this depends on external reporting being disabled. The cycle counter cannot be independently stopped, so the driver disables interrupt reporting and ignores it while inactive. Cache event mappings collapse read/write distinctions because the hardware does not separate them. The interrupt handler comments that `irq_work_run` requires interrupts disabled and is not compatible with PMU interrupts delivered as NMIs.

## Test/Build Signals
Build coverage requires 32-bit ARMv6 PMU platform support. Runtime tests should cover ARM1136/ARM1176 device-tree matching, event mapping for hardware/cache/raw events, cycle-counter allocation conflicts, two programmable counter allocation limits, enable/disable switching to NOP, overflow processing for each counter, no-IRQ counting mode through the common platform helper, and CPU hotplug reset behavior through the common core.
