# Research: sources/linux/drivers/accel/ethosu/ethosu_drv.h

## Purpose
- Defines the per-file private state for the Ethos-U DRM driver.

## Important APIs/Data Structures
- `struct ethosu_file_priv` holds the owning `ethosu_device` pointer and a `drm_sched_entity`.

## Control Flow
- The file-private struct is allocated in `ethosu_open()`, initialized through `ethosu_job_open()`, stored in `drm_file->driver_priv`, and later destroyed in `ethosu_postclose()`.

## Dependencies
- Included by `ethosu_drv.c` and `ethosu_job.c`.

## Integration Points
- Connects per-open userspace file handles to the shared GPU scheduler instance while keeping submission entities separate per file.

## Risks
- The struct is small but central to submission isolation; changes need to stay synchronized with open/close and scheduler-init code.

## Test/Build Signals
- Build signals: consistent struct access from the driver and job code.
- Runtime signals: each DRM file gets its own scheduler entity and closes cleanly.
