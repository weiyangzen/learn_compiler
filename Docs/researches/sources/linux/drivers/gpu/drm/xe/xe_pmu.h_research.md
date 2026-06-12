# Research: sources/linux/drivers/gpu/drm/xe/xe_pmu.h

## Purpose
`xe_pmu.h` exposes PMU registration for Xe, with a no-op stub when perf events are disabled.

## Important APIs/Data Structures
- `xe_pmu_register(struct xe_pmu *pmu)` registers perf PMU support when `CONFIG_PERF_EVENTS` is enabled.
- The header includes `xe_pmu_types.h` for `struct xe_pmu`.
- The disabled stub returns success.

## Control Flow
The header uses `IS_ENABLED(CONFIG_PERF_EVENTS)` to select the real declaration or inline stub at compile time.

## Dependencies
It depends on `xe_pmu_types.h` and the kernel perf-events configuration.

## Integration Points
- Device initialization can call `xe_pmu_register()` unconditionally.
- The real implementation lives in `xe_pmu.c`.

## Risks
- In perf-disabled builds, registration silently succeeds but no PMU is exposed.
- Callers should not assume `pmu->registered` becomes true after a successful stub return.

## Test/Build Signals
- Build matrix with perf enabled and disabled validates both paths.
- Runtime signal is presence or absence of `/sys/bus/event_source/devices/xe_*`.
