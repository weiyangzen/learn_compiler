# Research: sources/linux/drivers/accel/rocket/rocket_job.h

## Purpose
Declares Rocket job/task structures and the public scheduler/job API shared between core init, top-level DRM wiring, and the implementation in `rocket_job.c`.

## Important APIs/Data Structures
`struct rocket_task` stores a regcmd address and count. `struct rocket_job` contains the scheduler job base, BO handle arrays, task array, task progress index, scheduler/done fences, referenced IOMMU domain, and a refcount. It declares `rocket_ioctl_submit()`, `rocket_job_init()`, `rocket_job_fini()`, `rocket_job_open()`, `rocket_job_close()`, and `rocket_job_is_idle()`.

## Control Flow
This header has no executable flow, but its structs directly define what the IRQ, scheduler, and submit paths manipulate at runtime.

## Dependencies
Includes DRM driver and scheduler headers plus `rocket_core.h` and `rocket_drv.h` because the public API and job struct reference those types.

## Integration Points
Used by `rocket_core.c` for init/fini hooks, `rocket_drv.c` for ioctl registration and per-file scheduler setup, and `rocket_job.c` for the implementation.

## Risks
The header exposes the full internal job layout, so any field change must stay synchronized with the implementation and with callers that reason about in-flight jobs in `struct rocket_core`.

## Test/Build Signals
Build-time consistency across Rocket objects is the main signal. Runtime validation is indirect through job submission, IRQ completion, and idle checks.
