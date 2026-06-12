# Research: sources/linux/drivers/gpu/drm/v3d/v3d_sysfs.c

## Purpose
Provides a V3D sysfs attribute group exposing per-queue GPU job statistics to userspace.

## Important APIs/Data Structures
- `gpu_stats_show()` formats queue name, timestamp, completed jobs, and active runtime.
- `DEVICE_ATTR_RO(gpu_stats)` exposes a read-only sysfs file.
- `v3d_sysfs_init()` and `v3d_sysfs_destroy()` create and remove the attribute group on the device kobject.

## Control Flow
- A sysfs read obtains the `drm_device` from device driver data, converts it to `v3d_dev`, samples `local_clock()`, and iterates all `V3D_MAX_QUEUES`.
- For each queue it calls `v3d_get_stats()` and appends one tab-separated line with `sysfs_emit_at()`.

## Dependencies
- Depends on Linux sysfs helpers, local scheduler clock, V3D queue naming, and `struct v3d_stats` readers from the V3D driver.

## Integration Points
- Reads stats updated by `v3d_sched.c` job start/completion paths.
- The init/destroy functions are called by the V3D device lifetime code outside this file.

## Risks
- The output contract is textual and queue-order dependent; consumers may assume stable column names and queue names.
- Stats validity depends on scheduler code updating seqcount-protected values correctly.

## Test/Build Signals
- Build signal is successful linkage against V3D stats helpers.
- Runtime signal is a readable `gpu_stats` sysfs file with one header and one line per V3D queue.
