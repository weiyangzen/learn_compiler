# Research: sources/linux/drivers/gpu/drm/vc4/vc4_perfmon.c

## Purpose
Implements VC4 V3D performance monitor objects and ioctls for hardware performance counters. It lets each DRM file create counter configurations, start/stop an active monitor around GPU work, accumulate counter values, and copy results back to userspace.

## Important APIs/Data Structures
- `struct vc4_perfmon`: refcounted monitor with event selectors, accumulated `u64` counters, `ncounters`, and owning `vc4_dev`.
- `vc4_perfmon_get()` / `vc4_perfmon_put()`: lifetime helpers.
- `vc4_perfmon_start()` / `vc4_perfmon_stop()`: program `V3D_PCTRS`, clear/read `V3D_PCTR`, enable/disable `V3D_PCTRE`, and maintain `vc4->active_perfmon`.
- `vc4_perfmon_create_ioctl()`, `vc4_perfmon_destroy_ioctl()`, `vc4_perfmon_get_values_ioctl()`: user ABI entry points.
- Per-file `xarray` `vc4file->perfmons`: ID allocation and lookup.

## Control Flow
Open initializes the xarray. Create validates V3D availability, counter count, and event IDs, allocates a flexible perfmon, stores it in the xarray, and returns an ID. GPU submit paths can find and start a perfmon, stop it with optional capture, and accumulate hardware counter reads. Destroy erases by ID and stops the monitor if it is active. Close iterates all monitors, deletes them, and destroys the xarray.

## Dependencies
- Local `vc4_drv.h` for VC4 device/file/perfmon definitions.
- `vc4_regs.h` for V3D performance counter register offsets and masks.
- DRM ioctl request structs from the VC4 UAPI included through driver headers.
- Linux refcounting, xarray, allocation, and `copy_to_user()`.

## Integration Points
- Submit/job scheduling code owns the start/stop timing and `active_perfmon` invariant.
- UAPI constants `DRM_VC4_MAX_PERF_COUNTERS` and `VC4_PERFCNT_NUM_EVENTS` define accepted monitor shape.
- V3D register access macros connect this file to the hardware block.

## Risks
- The file is guarded for `vc4->gen > VC4_GEN_4`; using it on newer generation paths returns or warns rather than providing counters.
- Only one `vc4->active_perfmon` is supported, so scheduler paths must serialize or reject conflicting use.
- Counter accumulation depends on stop being called with `capture=true` at the right time; destroy of an active monitor deliberately stops without capture.
- Lookup takes a ref under xarray lock, so all external users must balance with `vc4_perfmon_put()`.

## Test/Build Signals
- Build verifies flexible allocation, xarray, UAPI, and V3D register definitions line up.
- Runtime test signals include ioctl success/failure for invalid event IDs, zero counters, missing V3D, destroyed IDs, and readback via `DRM_IOCTL_VC4_PERFMON_GET_VALUES`.
