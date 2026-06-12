# Research: sources/linux/drivers/perf/alibaba_uncore_drw_pmu.c

## Purpose
This file implements the Alibaba T-Head Yitian 710 DDR Sub-system Driveway uncore PMU driver. It exposes DDR subsystem events to perf, manages common counters and a cycle counter, handles overflow interrupts, and migrates PMU contexts during CPU hotplug.

## Important APIs/Data Structures
- `struct ali_drw_pmu` stores MMIO base, perf PMU, selected CPU, IRQ association, used counter bitmap, active perf events, and event IDs.
- `struct ali_drw_pmu_irq` represents a shared IRQ line with refcount, CPU affinity, and a list of PMU instances using it.
- Sysfs groups expose `events`, `format`, `cpumask`, and an identifier.
- Perf callbacks include `event_init`, `add`, `del`, `start`, `stop`, and `read`.
- ACPI IDs are `BABA5000` and legacy `ARMHD700`.

## Control Flow
Probe maps the PMU resource, derives a PMU name from the physical address, resets counters, enables common-counter overflow interrupts, clears status, initializes shared IRQ tracking, fills a `struct pmu`, and registers it with perf. Events reject sampling and per-task use, force execution on the PMU CPU, and allow only one hardware event per group. Non-cycle events allocate one of 16 common counters, program event select fields, set a preload value, and start the global counter block. The interrupt handler disables active counters, reads overflow status, updates overflowed perf events, clears status, and reenables non-stopped events.

## Dependencies
The driver depends on ACPI platform enumeration, MMIO register access, perf uncore PMU APIs, IRQ handling, CPU hotplug multi-state APIs, RCU list traversal, refcounting, and cpumask affinity helpers.

## Integration Points
It registers as a platform driver and perf PMU named `ali_drw_<resource-page>`. Sysfs event aliases map human-readable names to `attr.config` values. Shared IRQ bookkeeping allows several PMU instances to attach to the same IRQ while preserving one interrupt handler.

## Risks
The source notes an IRQ sharing workaround with MPAM, while PMU interrupts are not ideally shared. Counter reset in `event_init` affects the whole PMU, so concurrent event assumptions are deliberately restrictive. Shared IRQ lifetime uses refcounts plus RCU lists; removal must preserve ordering between list deletion, cpuhp removal, affinity hints, and memory free. The cycle event uses `hw.idx == -1`, so paths must keep it distinct from common counters.

## Test/Build Signals
Build coverage requires `CONFIG_ALIBABA_UNCORE_DRW_PMU` on ARM64 ACPI or COMPILE_TEST. Runtime signals include ACPI probe, `/sys/bus/event_source/devices/ali_drw_*`, event/format files, interrupt count updates under perf stat, overflow handling, and PMU context migration when the selected CPU goes offline.
