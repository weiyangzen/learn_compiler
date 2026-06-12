# Research: sources/linux/include/linux/perf/arm_pmu.h

## Purpose
Declares the generic ARM PMU driver interface used to bind ARM CPU PMUs into the Linux perf core.

## Important APIs/Data Structures
`ARMPMU_MAX_HWEVENTS` sets counter capacity by architecture. Event flags mark 64-, 47-, and 63-bit counters and are asserted to fit perf architecture flag space. `struct pmu_hw_events` tracks active perf events, used counter bitmap, per-CPU PMU pointer, IRQ, branch stack, and branch users. `struct arm_pmu` wraps `struct pmu` and supplies callbacks for IRQ handling, event enable/disable, index allocation, filtering, counter read/write, start/stop/reset, event mapping, and PMUv3 mapping. Probe helpers include `pmu_probe_info`, `PMU_PROBE()`, `ARM_PMU_PROBE()`, and XSCALE variants.

## Control Flow
Platform/ACPI probe code identifies a PMU, initializes `arm_pmu`, registers it with perf, requests IRQs, and uses callback hooks when perf schedules, starts, stops, reads, or interrupts events.

## Dependencies
Includes interrupt, perf event, platform device, sysfs, and CPU type headers. Conditional APIs depend on `CONFIG_ARM_PMU`, `CONFIG_ACPI`, and `CONFIG_KVM`.

## Integration Points
Architecture PMU implementations, KVM host PMU setup, sysfs event/format attributes, and perf core event scheduling meet at this header.

## Risks
Counter count differs between ARM and arm64. Event mapping arrays must correctly return unsupported sentinel values. IRQ handling may be NMI-like depending on platform. Callback misuse can desynchronize perf event state and hardware counters.

## Test/Build Signals
Builds with and without ARM PMU, ACPI, and KVM cover stubs and prototypes. Runtime perf tests should create hardware events, overflow interrupts, branch stack users, and sysfs format/event attributes.
