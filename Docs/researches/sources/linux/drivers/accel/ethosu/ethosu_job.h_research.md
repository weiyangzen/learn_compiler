# Research: sources/linux/drivers/accel/ethosu/ethosu_job.h

## Purpose
- Declares the Ethos-U scheduler-job structure and the public submission or setup interfaces used by the rest of the driver.

## Important APIs/Data Structures
- Main job container: `struct ethosu_job`.
- Exported functions: `ethosu_ioctl_submit()`, `ethosu_job_init()`, `ethosu_job_fini()`, `ethosu_job_open()`, `ethosu_job_close()`.

## Control Flow
- The struct groups command-stream BO, region BOs, SRAM usage, scheduler base object, and both completion fences, which together define the lifecycle managed by `ethosu_job.c`.

## Dependencies
- Includes `drm/gpu_scheduler.h` and depends on register-region count constants from `ethosu_device.h` through transitive includes in the implementation.

## Integration Points
- Shared by `ethosu_drv.c` and `ethosu_job.c` so probe, file-open, and submit paths all manipulate the same job layout.

## Risks
- The struct layout encodes ownership of BO and fence references; misuse across cleanup paths would create leaks or UAF bugs.

## Test/Build Signals
- Build signals: scheduler and driver code compile against the same job definition.
- Runtime signals: consistent job allocation, submission, and cleanup behavior.
