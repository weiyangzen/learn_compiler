# Research: sources/linux/drivers/perf/fujitsu_uncore_pmu.c

## Purpose
`fujitsu_uncore_pmu.c` implements perf PMUs for Fujitsu uncore MAC and PCI performance monitor blocks discovered through ACPI. It exposes event aliases, manages eight counters per PMU, handles overflow IRQs, and migrates uncore perf contexts to CPUs local to the PMU device.

## Important APIs/data structures
- `enum fujitsu_uncore_pmu` distinguishes MAC and PCI PMU device types.
- `struct uncore_pmu` stores counter count, perf PMU, MMIO registers, active event array, bitmap allocation mask, CPU, IRQ, and device pointer.
- Register definitions cover per-counter count/control/event type registers plus global control, counter enable, interrupt enable, and overflow status registers.
- Sysfs format exposes `event` as `config:0-7`; separate MAC and PCI event groups provide event aliases.
- Perf callbacks include event init/add/del/start/stop/read and PMU enable/disable.

## Control flow
ACPI probe reads the device UID, allocates `uncore_pmu`, chooses the event group and PMU name from the ACPI device type, maps MMIO, initializes the hardware block, requests an IRQ, sets IRQ affinity to the chosen CPU, registers CPU hotplug, and registers the perf PMU. Event init rejects sampling and per-task events and checks that a group can fit in the available counters. Add finds a free bitmap region, records the event in the counter slot, and optionally starts. Start resets the counter, writes event type, enables counter interrupt, and enables the counter. IRQ reads and clears overflow status and updates active events for set bits.

## Dependencies
The driver depends on ACPI match data, platform resources, MMIO, interrupt APIs, perf core, CPU hotplug, bitmap allocation helpers, and node-local CPU selection.

## Integration points
ACPI IDs `FUJI200C` and `FUJI200D` select MAC and PCI PMUs. PMU names encode UID fields, such as MAC IOD/MAC/channel or PCI IOD/PCI identifiers. Sysfs exposes format, events, and cpumask groups. Hotplug callbacks migrate contexts and IRQ affinity toward CPUs on the PMU's NUMA node.

## Risks
- The PMU advertises `PERF_PMU_CAP_NO_INTERRUPT` even though the driver requests and handles overflow IRQs, so capability semantics should be reviewed if behavior changes.
- Event validation only counts group members, not event-code validity beyond the 8-bit mask.
- UID bitfield naming is embedded in sysfs PMU names; firmware UID layout changes would affect userspace.
- The overflow update path assumes simple wrapping subtraction from 64-bit counters.

## Test/build signals
Build requires ACPI, platform, IRQ, and perf support. Runtime signals include ACPI-created PMUs with MAC/PCI names, visible event aliases, successful `perf stat` on several grouped events up to eight counters, overflow IRQ delivery, and context/IRQ migration when the owner CPU goes offline.
