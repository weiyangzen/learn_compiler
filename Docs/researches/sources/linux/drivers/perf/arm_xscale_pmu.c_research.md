# Research: sources/linux/drivers/perf/arm_xscale_pmu.c

## Purpose
This file implements ARMv5 XScale PMU support for two hardware variants: XScale1 with two event counters plus a cycle counter, and XScale2 with four event counters plus a cycle counter. It maps perf events, programs XScale coprocessor PMU registers, handles overflows, allocates counters, and probes the active variant by CPU ID through the common ARM PMU platform helper.

## Important APIs/Data Structures
`enum xscale_perf_types` defines event encodings shared by both variants, and `enum xscale_counters` defines the cycle counter plus up to four event counters. `xscale_perf_map` and `xscale_perf_cache_map` translate generic perf events. `xscale1pmu_init` and `xscale2pmu_init` install variant-specific callbacks and counter masks. The common map callback is `xscale_map_event`, using an 8-bit raw mask.

XScale1 has PMNC fields for two event selectors, interrupt enables, and overflow flags. XScale2 separates PMNC control, overflow flags, event-select, and interrupt-enable registers and supports two additional event counters.

## Control Flow
The platform driver has no OF match table. Its probe calls `arm_pmu_device_probe` with `xscale_pmu_probe_table`, so `arm_pmu_platform.c` reads the current CPU ID and calls `xscale1pmu_init` or `xscale2pmu_init` for matching XScale architecture IDs.

For XScale1, event enable updates PMNC event selector and interrupt-enable bits; disable clears interrupt enable and selects `XSCALE_PERFCTR_UNUSED` for event counters. Overflow handling reads PMNC, writes it back with global enable cleared to clear flags and stop counting during processing, updates/reloads each overflowed event, runs irq work, then re-enables PMU. Counter allocation gives CPU cycles the cycle counter and tries event counter1 before counter0 for other events.

For XScale2, enable/disable manipulate separate interrupt-enable and event-select registers and clear the relevant overflow flag on disable. Overflow handling disables PMU, reads and clears the overflow flag register, processes active counters, runs irq work, and re-enables. Counter allocation reuses the XScale1 policy first, then tries counter3 and counter2 for additional events. Start clears 64-bit mode and enables the PMU; stop clears global enable.

## Dependencies
The driver depends on ARMv5/XScale coprocessor 14 PMU registers, common ARM PMU event accounting and platform probing, CPUID-based probe matching, IRQ register access, and perf overflow APIs. It is tied to legacy 32-bit ARM XScale CPU IDs.

## Integration Points
The common platform helper parses IRQs, allocates the PMU, probes the CPU ID table, requests IRQs, and registers with perf. The common ARM PMU core supplies generic perf callbacks, period update logic, hotplug, and PM integration. Perf users see PMU names `armv5_xscale1` or `armv5_xscale2` depending on the probed CPU.

## Risks
XScale1 has a documented A-stepping overflow erratum where a second overflow can clear a previous overflow bit with no workaround. Both variants disable the global PMU while processing overflows; missing re-enable on unusual paths would halt counting. XScale2 start explicitly disables 64-bit mode, so assumptions about counter width must remain 32-bit. Cache mappings share the usual legacy limitation that not every generic cache dimension is representable. The code relies on CPUID probing rather than firmware match data.

## Test/Build Signals
Build coverage requires 32-bit ARM XScale PMU support. Runtime tests should cover CPUID selection of XScale1 and XScale2, hardware/cache/raw event mapping, cycle-counter allocation, event-counter exhaustion for two-counter and four-counter variants, enable/disable register programming, overflow update/reload for all counters, XScale2 overflow flag clearing, no-IRQ counting mode through the platform helper, and CPU hotplug reset through the common ARM PMU core.
