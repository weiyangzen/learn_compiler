# Research: sources/linux/drivers/gpu/drm/xe/xe_pmu.c

## Purpose
`xe_pmu.c` registers a Xe perf PMU and exposes device-wide events for GT C6 residency, GT frequency, and engine activity counters.

## Important APIs/Data Structures
- PMU event ids include `GT_C6_RESIDENCY`, `ENGINE_ACTIVE_TICKS`, `ENGINE_TOTAL_TICKS`, `GT_ACTUAL_FREQUENCY`, and `GT_REQUESTED_FREQUENCY`.
- Config bitfields encode GT id, SR-IOV function id, engine class, engine instance, and event id.
- `xe_pmu_register()` initializes `struct pmu`, sysfs format/event groups, supported-event bits, and perf callbacks.
- Perf callbacks include event init, add, delete, start, stop, read, update, and destroy.
- `event_to_gt()` and `event_to_hwe()` translate perf config into Xe objects.

## Control Flow
Registration skips SR-IOV VFs, builds a `xe_<pci-name>` PMU name, installs static format groups and dynamic event groups, computes supported events, registers with perf, then adds a device-managed unregister action. Event initialization validates PMU type, no sampling, CPU validity, supported id, no branch stack, and event-specific parameters. Root events take a DRM device reference, a runtime-PM reference, and forcewake where needed. Reads dispatch to GT idle residency, GuC engine activity, or GuC PC frequency helpers; counter updates use deltas except for instantaneous frequency events.

## Dependencies
This file depends on Linux perf PMU/sysfs APIs, DRM device refs, Xe device/GT lookup, forcewake, GT idle, GuC engine activity, GuC PC, hardware-engine lookup, runtime PM, and SR-IOV PF helpers.

## Integration Points
- Registered during device setup via the `xe_pmu` embedded in `xe_device`.
- User space consumes events under `/sys/bus/event_source/devices/xe_*` and through `perf`.
- Engine activity events depend on GuC support and can include PF/VF function ids on PFs.
- Runtime PM and forcewake keep hardware readable while events exist.

## Risks
- Config validation must reject invalid GT, engine, and SR-IOV function combinations to avoid reading wrong counters.
- Frequency events are instantaneous, not monotonic, and are accumulated differently from counters.
- Forcewake allocation and release are tied to perf event lifetime; leaks would pin GT power.
- `XE_PMU_MAX_GT` is build-checked against `XE_MAX_GT_PER_TILE`, so topology expansion requires PMU updates.

## Test/Build Signals
- Build requires `CONFIG_PERF_EVENTS` implementation paths.
- Sysfs event and format files confirm registration and supported-event visibility.
- `perf stat` on GT C6, frequency, and engine counters validates read/update behavior.
- SR-IOV PF tests should validate function-id filtering and per-function engine activity.
