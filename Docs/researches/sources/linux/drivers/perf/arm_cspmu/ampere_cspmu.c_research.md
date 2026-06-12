# Research: sources/linux/drivers/perf/arm_cspmu/ampere_cspmu.c

## Purpose
`ampere_cspmu.c` is the Ampere backend for the generic Arm CoreSight Architecture PMU driver. It supplies AmpereOne MCU PMU event aliases, format fields, PMU naming, filter programming, and event validation.

## Important APIs/Data Structures
`struct ampere_cspmu_ctx` stores the generated PMU name and pointers to event and format attribute arrays. `ampereone_mcu_pmu_event_attrs` exposes MCU events such as command sends, hazards, queue thresholds, retry events, DRAM error events, run lengths, and cycles. `ampereone_mcu_format_attrs` defines `event`, `threshold`, `rank`, and `bank` fields.

The backend fills `struct arm_cspmu_impl_ops` callbacks for `set_cc_filter`, `set_ev_filter`, `validate_event`, `get_name`, `get_event_attrs`, and `get_format_attrs`. It registers through `arm_cspmu_impl_register()` with implementer ID `ARM_CSPMU_IMPL_ID_AMPERE`.

## Control Flow
Module init registers the Ampere implementation descriptor. When the generic driver matches an Ampere PMIIDR, it calls `ampere_cspmu_init_ops()`, which allocates backend context, installs the MCU event and format tables, assigns a name `ampere_mcu_pmu_<id>` using an IDA, stores the context in `cspmu->impl.ctx`, and overrides selected generic callbacks.

During event start, the generic driver calls `ampere_cspmu_set_ev_filter()` for non-cycle events. That callback writes `threshold`, `rank`, and `bank` from perf config fields to PMAUXR0, PMAUXR1, and PMAUXR2. The cycle filter callback intentionally does nothing because PMCCFILTR is RES0 on this PMU. Validation ensures all events in a group and all currently active events use the same global filter values.

## Dependencies
The file depends on `arm_cspmu.h`, generic CoreSight PMU registers, Linux module APIs, MMIO writes, topology/IDA helpers, and the generic backend registration exported by `arm_cspmu.c`.

## Integration Points
The only external integration is the backend registration pair `arm_cspmu_impl_register()` and `arm_cspmu_impl_unregister()`. At runtime, the generic `arm_cspmu` driver owns probing, IRQs, counters, CPU affinity, and perf registration; this backend supplies vendor-specific attributes and filter semantics.

## Risks
The Ampere MCU filter registers are global to the PMU, so mixed filters across active events are rejected. `ampere_cspmu_format_name()` allocates an IDA ID but there is no visible ID release on remove, so repeated device removal/reprobe could leak IDs within the module lifetime. The implementation matches all Ampere CoreSight PMUs by implementer ID, but the event list and help text are MCU-specific, so future Ampere products may require product-specific matching.

## Test/Build Signals
Build signals include successful compilation when `CONFIG_AMPERE_CORESIGHT_PMU_ARCH_SYSTEM_PMU` is enabled and exported generic symbols resolve. Runtime signals include PMUs named `ampere_mcu_pmu_<id>`, MCU event aliases under sysfs, `threshold/rank/bank` format files, rejection of groups with conflicting filters, and no PMCCFILTR write for cycle events.
