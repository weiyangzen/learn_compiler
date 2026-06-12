# Research: sources/linux/drivers/perf/arm_dmc620_pmu.c

## Purpose
`arm_dmc620_pmu.c` implements a perf PMU driver for the Arm DMC-620 memory controller. It exposes clkdiv2 and clk counter events, supports mask/match filtering, handles shared IRQs across DMC instances, and registers one PMU per memory controller instance.

## Important APIs/Data Structures
`struct dmc620_pmu` owns the perf PMU, mapped PMU base, shared IRQ object, list node, used-counter bitmap, and active event pointers. `struct dmc620_pmu_irq` represents a shared interrupt line with refcount, owner CPU, hotplug node, and list of PMUs sharing that IRQ. `struct dmc620_pmu_event_attr` backs sysfs event aliases with event ID and clkdiv2 selection.

Perf config fields are generated through macros: `mask` in `config`, `match` in `config1`, and `invert`, `incr`, `event`, and `clkdiv2` in `config2`. Counter space is split into eight clkdiv2 counters and two clk counters.

## Control Flow
Module init installs a CPU hotplug teardown state and registers the ACPI platform driver. Probe allocates the PMU object, initializes perf callbacks and attributes, maps the resource, disables all counters, clears overflow status, acquires the platform IRQ through the shared-IRQ registry, formats the PMU name as `arm_dmc620_<physical_page>`, and registers with perf.

Event init rejects sampling and task-bound events, forces event CPU to the IRQ owner CPU, initializes `hw.idx`, and restricts groups to a single hardware event plus software events because the hardware cannot atomically disable all counters. Event add reserves a counter from the clkdiv2 or clk pool, stores mask and match halves into counter registers, optionally starts, and updates the user page. Start sets the half-range period and enables the counter with event/increment/invert control bits. Stop disables, updates, and marks the event stopped. The IRQ handler disables active counters for each PMU sharing the IRQ, reads combined overflow status, updates and reinitializes overflowing events, clears status registers, and re-enables non-stopped events.

## Dependencies
The driver depends on ACPI ID `ARMHD620`, platform resources, perf uncore APIs, IRQ and CPU hotplug APIs, mutexes, RCU list traversal, refcounts, and MMIO accessors. It has no OF match table in this file.

## Integration Points
Perf integration is a `struct pmu` with `event_init`, add/delete, start/stop, read, and sysfs attr groups. Shared IRQ integration uses a global list keyed by IRQ number and migrates all PMU contexts on that IRQ during CPU teardown. Sysfs exposes `events`, `format`, and `cpumask`.

## Risks
The hardware lacks an atomic all-counter disable, so the driver only allows one hardware event in a group and must disable/re-enable counters in the IRQ handler to avoid races while clearing overflow status. IRQ objects are manually refcounted and shared under locks; remove paths must call `synchronize_rcu()` after teardown failures. Counter allocation depends on the `clkdiv2` config bit, and clk events have only two counters. Overflow status clearing writes zero rather than a bitmask, which is hardware-specific and must not be generalized without checking the spec.

## Test/Build Signals
Build signals include successful ACPI/platform/perf compilation and no unresolved `kzalloc_obj` or hotplug APIs. Runtime signals include PMUs named `arm_dmc620_<addr>`, visible clkdiv2/clk event aliases, working mask/match formats, shared IRQ refcounting across multiple controllers, and CPU hotplug migration of IRQ affinity. Perf tests should cover one clkdiv2 event, one clk event, mask/match filtering, rejection of multi-hardware-event groups, and overflow accounting.
