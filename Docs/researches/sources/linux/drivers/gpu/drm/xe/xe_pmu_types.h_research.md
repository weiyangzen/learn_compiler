# Research: sources/linux/drivers/gpu/drm/xe/xe_pmu_types.h

## Purpose
`xe_pmu_types.h` defines the per-device PMU state embedded in `xe_device`.

## Important APIs/Data Structures
- `XE_PMU_MAX_GT` currently caps PMU GT encoding expectations at two GTs.
- `struct xe_pmu` contains the Linux `struct pmu`, registration state, registered PMU name, and a bitmap of supported event ids.

## Control Flow
This header has no runtime control flow. `xe_pmu.c` mutates and consumes the fields during registration, event visibility, and unregister.

## Dependencies
It includes Linux perf-event and spinlock type headers because `struct pmu` is embedded.

## Integration Points
- `xe_device` embeds `struct xe_pmu`.
- `xe_pmu_register()` initializes `base`, `name`, `registered`, and `supported_events`.
- Event visibility and validation check `supported_events`.

## Risks
- `supported_events` is a `u64`, so event ids must remain below 64 unless the representation changes.
- `registered` gates event operations during unregister; incorrect updates can race with perf callbacks.
- Topology growth beyond the current max GT assumption requires changes in `xe_pmu.c` and this header.

## Test/Build Signals
- Compile coverage validates embedding and PMU callback assignment.
- PMU registration and event visibility validate field initialization.
