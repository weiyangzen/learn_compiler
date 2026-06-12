# Research: sources/linux/drivers/perf/arm_cspmu/arm_cspmu.c

## Purpose
`arm_cspmu.c` is the generic driver for MMIO-based Arm CoreSight Architecture System PMUs. It handles device probing, counter allocation, event programming, overflow IRQs, CPU affinity, sysfs attribute construction, and dynamic vendor backend registration.

## Important APIs/Data Structures
The primary runtime object is `struct arm_cspmu`, defined in the header and populated here with device pointers, MMIO pages, associated/active CPU masks, IRQ, PMCFGR-derived capabilities, logical counter mappings, hardware event state, sysfs attribute groups, and selected implementation backend. `struct arm_cspmu_hw_events` tracks active perf events and the used logical counter bitmap.

Default sysfs attributes expose `cycles`, `event`, `filter`, `filter2`, `identifier`, `cpumask`, and `associated_cpus`. Default implementation operations provide event/format attributes, PMU name and identifier generation, cycle-event detection, event type extraction, and filter writes. The exported backend APIs are `arm_cspmu_impl_register()`, `arm_cspmu_impl_unregister()`, `arm_cspmu_sysfs_event_show()`, and, on ACPI Arm64, `arm_cspmu_acpi_dev_get()`.

## Control Flow
Module init installs a multi-instance CPU hotplug state and registers the platform driver. Device probe allocates `arm_cspmu`, maps page 0 and optional page 1, reads PMCFGR, derives counter count/width/cycle-counter mapping, allocates event slots, requests an optional IRQ, discovers associated CPUs from ACPI APMT, OF `cpus`, or all possible CPUs, initializes vendor ops, and registers the perf PMU.

Event init rejects sampling and task-bound events, verifies requested CPU association, pins the event to the active owner CPU, validates group counter availability, and caches vendor event type in `hw.config`. Event add reserves a logical counter, maps it to a physical counter, stores the perf event, and optionally starts. Event start initializes the counter to half range, writes event type and filters or cycle filter, clears stopped state, and enables counter and interrupt bits. Event stop disables the counter and interrupt, optionally resets vendor filters, updates software count, and marks the event stopped/up-to-date. IRQ handling stops all counters, reads and clears overflow status registers, updates and reprograms overflowing events, then restarts counters.

Vendor backend selection starts with generic ops, reads PMIIDR or constructs it from PMPIDR registers, applies ACPI override if present, finds a matching implementer entry, and either calls registered backend init ops or requests the backend module and returns probe defer. Backend unregister unbinds devices using that backend before clearing the match entry.

## Dependencies
The driver depends on platform devices, OF matching `arm,coresight-pmu`, ACPI APMT data, cache/CPU topology, perf uncore APIs, CPU hotplug, IRQ affinity, MMIO accessors including non-atomic 64-bit hi/lo helpers, module loading, and vendor backends declared in `arm_cspmu.h`.

## Integration Points
Perf integration is through a dynamically registered `struct pmu` with standard uncore callbacks and capabilities `PERF_PMU_CAP_NO_EXCLUDE`, plus `PERF_PMU_CAP_NO_INTERRUPT` if no IRQ is present. Sysfs attribute groups are dynamically allocated so vendor backends can provide event and format arrays. CPU hotplug migrates PMU context and IRQ affinity between associated CPUs. Vendor modules integrate through `arm_cspmu_impl_register()` and module names `nvidia_cspmu` and `ampere_cspmu`.

## Risks
PMU counter width and atomic 64-bit access vary by hardware and firmware flags; bad `reg-io-width` or APMT atomic data can cause torn reads or unnecessary hi/lo polling. The logical cycle counter may map to physical counter 31 even when logical counters are fewer, so counter index translation must stay correct. Probe can defer until backend modules register. Optional IRQ support means non-interrupt PMUs depend on perf reads rather than overflow interrupts. Backend modules can override filter semantics and validation, so generic code must tolerate absent optional callbacks.

## Test/Build Signals
Build signals include successful compilation of base and vendor-module combinations and exported symbol resolution. Runtime signals include PMU names such as `arm_cspmu_*` or vendor names, correct `identifier`, populated event/format groups, active and associated CPU masks, successful optional IRQ request, and counts increasing for raw events. Useful tests include 32-bit and 64-bit counter paths, no-IRQ mode, cycle-counter allocation, group overcommit rejection, CPU hotplug migration, and vendor module probe deferral/retry.
