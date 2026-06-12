# Research: sources/linux/drivers/perf/arm_smmuv3_pmu.c

## Purpose
This file implements perf support for ARM SMMUv3 Performance Monitor Counter Group devices. These PMUs count SMMU transaction and translation events, expose optional stream-ID filtering, handle MMIO counters and overflow interrupts, manage MSI or wired IRQ setup, and register each PMCG as a standalone uncore-style perf PMU.

## Important APIs/Data Structures
The central data structure is `struct smmu_pmu`, which stores the `struct pmu`, MMIO bases, relocatable counter base, supported-event bitmap, active events, used-counter bitmap, IRQ, preferred CPU, counter count and mask, IIDR, options, and whether filtering is global or per-counter.

Perf callbacks are `smmu_pmu_event_init`, `smmu_pmu_event_add`, `smmu_pmu_event_del`, `smmu_pmu_event_start`, `smmu_pmu_event_stop`, `smmu_pmu_event_read`, `smmu_pmu_enable`, and `smmu_pmu_disable`. HiSilicon erratum paths replace enable/disable with `smmu_pmu_enable_quirk_hip08_09` and `smmu_pmu_disable_quirk_hip08_09`. Sysfs exposes `cpumask`, architected `events`, `format` fields for `event`, `filter_stream_id`, `filter_span`, `filter_enable`, and optional `identifier`.

## Control Flow
Probe allocates `struct smmu_pmu`, maps the PMCG register resource, reads `SMMU_PMCG_CFGR`, maps the relocated counter page when present, obtains an optional IRQ, reads CEID0/CEID1 into the supported-event bitmap, computes the number of counters and counter width, records global-filter mode, resets the device, sets up MSI or a platform IRQ, reads IIDR or CoreSight PIDR-derived identity, applies ACPI model quirks, chooses a preferred CPU, registers CPU hotplug migration, and finally calls `perf_pmu_register` with a name derived from the PMCG physical page address.

Event initialization accepts only events for this PMU type, rejects sampling and per-task mode, validates the event ID against supported events, checks group compatibility, forces all events onto the PMU's preferred CPU context, and ensures group size does not exceed counter count. Add finds a free counter, applies stream-ID filtering, stores the event, enables the counter interrupt, and optionally starts. Start sets the period or reads the current value on read-only-counter platforms, then enables counting. Stop disables the counter and updates software count. Delete disables interrupt, removes the event pointer, and clears the counter bit.

Filtering is either per-counter or global. Per-counter PMCGs program EVTYPER and SMR for the selected counter. Global-filter PMCGs allow only events with filter settings matching the first scheduled event; other counters only receive the event type.

IRQ handling reads overflow status from `OVSSET0`, clears the flags, updates each overflowed event, and reloads its period. CPU hotplug migrates the perf context and IRQ affinity away from the preferred CPU when it goes offline.

## Dependencies
The driver depends on platform-device probing, MMIO accessors, perf uncore PMU callbacks, CPU hotplug, IRQ affinity, MSI platform-device helpers, ACPI IORT model data for quirks, OF matching for `arm,smmu-v3-pmcg`, sysfs perf-event attributes, and SMMUv3 PMCG register layout.

## Integration Points
SMMUv3 PMCG platform devices are created by firmware enumeration outside this file. Perf users open events such as `smmuv3_pmcg_<addr>/transaction,.../` against the registered PMU. IRQ/MSI setup integrates with platform MSI domains when `SMMU_PMCG_CFGR_MSI` is set, otherwise uses the platform IRQ. ACPI model IDs select HiSilicon HIP08/HIP09 workarounds. CPU hotplug migration keeps this device PMU's perf context on an online CPU.

## Risks
Sampling and task mode are intentionally unsupported; callers must use counting mode on a CPU context. Global stream-ID filtering can reject otherwise valid event groups if filters differ. Counter width calculation and read-only-counter quirks affect overflow accounting; read-only counters assume sufficiently wide hardware to avoid missed wraps. MSI setup silently falls back only if a wired IRQ exists; missing IRQ setup fails probe. HiSilicon harden-disable writes invalid event types to used counters, which must be restored on re-enable. The driver handles up to 64 counters, matching the 64-bit register operations.

## Test/Build Signals
Build coverage requires the ARM SMMUv3 PMCG driver and perf event support. Runtime tests should check PMU naming, sysfs event visibility from CEID bits, exact and span stream-ID filters, global-filter group rejection, per-counter filter independence, counting add/start/stop/delete, overflow IRQ reload, MSI and non-MSI interrupt paths, CPU hotplug migration and IRQ affinity updates, ACPI HiSilicon read-only/harden-disable options, relocated-counter resource mapping, and remove/shutdown disable behavior.
