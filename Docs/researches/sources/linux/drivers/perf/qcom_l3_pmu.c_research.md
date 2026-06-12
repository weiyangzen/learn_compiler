# Research: sources/linux/drivers/perf/qcom_l3_pmu.c

## Purpose

This file implements the Qualcomm L3 cache slice PMU driver. Each hardware slice is registered as a separate uncore perf PMU, exposing L3 cache events such as cycles, read hits/misses, and write hits/misses. The driver supports normal 32-bit counters and chained 64-bit "long counter" mode, leaving aggregation across distributed cache slices to userspace.

## Important APIs/Data Structures

- `struct l3cache_pmu` wraps `struct pmu`, the MMIO base, active event pointers, a counter allocation bitmap, a CPU hotplug node, and the exported reader `cpumask`.
- `struct l3cache_event_ops` abstracts counter operations for standard 32-bit counters and chained 64-bit counters.
- `event_uses_long_counter()`, `event_num_counters()`, and `get_event_type()` decode `perf_event_attr.config`, where bits 0-7 hold the event and bit 32 selects chained counters.
- Sysfs format/event/cpumask groups expose `event`, `lc`, symbolic event names, and the CPU userspace should bind perf events to.

## Control Flow

- `register_qcom_l3_cache_pmu_driver()` installs a multi-instance CPU hotplug state and registers the ACPI platform driver.
- `qcom_l3_cache_pmu_probe()` requires an ACPI companion, builds a name from parent/device UIDs, maps MMIO, resets the PMU, requests the overflow IRQ, adds the hotplug instance, and calls `perf_pmu_register()`.
- `qcom_l3_cache__event_init()` rejects wrong PMU types, sampling, per-task use, and impossible groups, then pins the event to the PMU cpumask CPU.
- `qcom_l3_cache__event_add()` allocates one or two adjacent counters with `bitmap_find_free_region()`, stores the event, and optionally starts it.
- 32-bit counters use overflow interrupts on MSB toggle; 64-bit counters chain adjacent even/odd counters and rely on direct 64-bit reads without IRQ maintenance.

## Dependencies

- Kernel perf core APIs, CPU hotplug, platform devices, ACPI matching, IRQ handling, bitmap helpers, and MMIO accessors.
- Hardware register definitions in this file define the complete programming contract for L3 perfmon and basic counter blocks.
- ACPI ID `QCOM8081` is the only match table entry.

## Integration Points

- Perf userspace sees PMU instances named like `l3cache_<socket>_<slice>` with sysfs events and formats.
- CPU hotplug callbacks maintain a valid reader CPU and migrate perf contexts when the chosen CPU goes offline.
- The IRQ handler updates active 32-bit events when overflow status bits are set.

## Risks

- Long counters require adjacent counter pairs; allocation or group validation mistakes can break this invariant.
- The PMU is uncore and shared, so accepting per-task or sampling events would produce misleading attribution.
- Register ordering matters: reset and enable paths use explicit barriers or ordered writes to avoid enabling partially programmed counters.
- CPU hotplug errors after PMU registration could leave unusable cpumasks if not unwound carefully.

## Test/Build Signals

- Build coverage requires the driver to compile with ACPI, perf events, platform device, and CPU hotplug support.
- Runtime signal is PMU registration in dmesg and sysfs entries under `/sys/bus/event_source/devices/l3cache_*`.
- Perf smoke tests can use `perf stat -a -e l3cache_*/cycles/` and event aliases such as `read-miss`.
- Long-counter behavior is exercised by adding `lc=1` in the event format and verifying two-counter allocation does not collide with other events.
