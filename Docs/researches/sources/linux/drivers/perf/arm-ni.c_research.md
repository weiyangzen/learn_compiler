# Research: sources/linux/drivers/perf/arm-ni.c

## Purpose
`arm-ni.c` implements the perf PMU driver for Arm NI-700-family Network-on-Chip PMUs, including NI-700, NI-710AE, NoC S3, and SI L1 part IDs. It discovers clock-domain PMU nodes, exposes per-domain PMU instances, routes leaf-node event selectors, and handles cycle and event counter overflows.

## Important APIs/Data Structures
`struct arm_ni` is the device-level object with the global mapping, part ID, instance ID, selected owner CPU, CPU hotplug node, and flexible array of clock domains. `struct arm_ni_cd` represents one clock domain and owns a PMU base, IRQ, optional IRQ-sharing friend, `struct pmu`, discovered units, eight event counters, and one cycle counter. `struct arm_ni_unit` describes a selectable unit with `pmusela` register address, node type, node ID, non-secure accessibility, and packed event selector state.

Perf configuration is encoded in `config` as `type`, `nodeid`, and `eventid`. `NI_PMU` type is used for the dedicated cycle counter. Event sysfs aliases list node types such as ASNI, AMNI, HSNI, HMNI, PMNI, TSNI, TMNI, CMNI, and cycles; visibility is dynamic and only exposes node types present and accessible in the clock domain.

## Control Flow
Module init creates a CPU hotplug state and registers the `arm-ni` platform driver. Probe maps the full configuration resource without claiming it, verifies the global node, reads the part number from peripheral ID registers, counts clock domains by walking global, voltage, and power domains, allocates `struct arm_ni` with enough `cds`, and registers hotplug ownership.

For each discovered clock-domain node, `arm_ni_init_cd()` enumerates child units, detects the PMU child, tests non-secure accessibility of PMU and selectable units, requests the PMU page, resets counters and overflow state, reads the per-domain IRQ, builds a perf PMU, and registers it as `arm_ni_<device_id>_cd_<domain_id>`. After all domains are registered, `arm_ni_init_irqs()` requests IRQs, links same-IRQ domains through `irq_friend`, sets affinity to the selected CPU, enables overflow interrupts, and enables unique IRQ lines.

Event init rejects sampling, binds events to `ni->cpu`, flags NI-7xx layout differences, validates cycle events or looks up a matching accessible unit by type/node ID. Event add reserves either the cycle counter or a free event counter, writes the selected event ID into the unit's PMUSEL state, initializes the counter at a negative half-range value, writes `PMEVTYPER`, and optionally starts counting. IRQ handling walks a domain and its `irq_friend` chain, handles cycle and event counter overflow bits, reads and reinitializes overflowing counters, then clears overflow status.

## Dependencies
The driver depends on platform devices, OF/ACPI matching, perf uncore APIs, IRQ management, CPU hotplug, NUMA-aware CPU selection, and relaxed MMIO helpers including `lo_hi_writeq_relaxed()`. Firmware bindings include OF compatible `arm,ni-700` and ACPI ID `ARMHCB70`.

## Integration Points
The integration point with perf is one PMU per accessible clock domain with standard `pmu_enable`, `pmu_disable`, `event_init`, `add`, `del`, `start`, `stop`, and `read` callbacks. Sysfs exposes event templates, format fields, cpumask, and identifier. CPU hotplug migrates all domain PMU contexts and IRQ affinities to a CPU on the device NUMA node where possible.

## Risks
The discovery path assumes the node hierarchy is globally mapped and that only PMU pages can be exclusively requested. Non-secure access probing is essential; inaccessible PMUs or units are skipped or hidden. Shared IRQ chaining relies on domains being adjacent in `cds` as linked by `irq_friend`. NI-7xx and newer parts use different counter offsets and PMUSEL discovery paths. Event groups are limited to one cycle counter and eight event counters per clock domain, and invalid node IDs are rejected only during event init.

## Test/Build Signals
Build signals are clean compilation with OF and ACPI variants and no missing register helpers. Runtime signals include one or more `arm_ni_*_cd_*` perf PMUs, visible events matching discovered non-secure node types, working `identifier`, and IRQ affinity following CPU hotplug. Perf smoke tests should cover cycles, one leaf-node event with explicit node ID/event ID, counter overflow, and a group that reaches the eight-counter limit.
