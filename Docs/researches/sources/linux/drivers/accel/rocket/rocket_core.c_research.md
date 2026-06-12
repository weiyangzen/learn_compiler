# Research: sources/linux/drivers/accel/rocket/rocket_core.c

## Purpose
Initializes and tears down one hardware NPU core: resets, clocks, register mappings, DMA mask, runtime PM policy, IOMMU group lookup, scheduler/job support, and hardware reset sequencing.

## Important APIs/Data Structures
Main entry points are `rocket_core_init()`, `rocket_core_fini()`, and `rocket_core_reset()`. The state lives in `struct rocket_core` from `rocket_core.h`, especially the reset/clock arrays, MMIO bases, IOMMU group, scheduler, and reset workqueue fields.

## Control Flow
`rocket_core_init()` obtains reset controls and clocks, maps `pc`, `cna`, and `core` register resources, sets a 40-bit DMA mask, grabs the IOMMU group, initializes job scheduling via `rocket_job_init()`, then enables runtime PM and briefly resumes the device to read/log the core version. `rocket_core_fini()` tears down PM, releases the IOMMU group, and finalizes job support. `rocket_core_reset()` performs a short assert/deassert pulse on the bulk reset lines.

## Dependencies
Depends on platform resource lookup, reset/clock bulk APIs, DMA and IOMMU helpers, runtime PM, and the job subsystem in `rocket_job.c`.

## Integration Points
Called from `rocket_drv.c` for each probed core. The runtime PM enablement here is paired with the suspend/resume callbacks in `rocket_drv.c`, while the scheduler objects created here are consumed by `rocket_job.c`.

## Risks
Initialization order matters: the job scheduler is created before runtime PM resume, but job execution later assumes the IOMMU group and MMIO resources are valid. Errors after partial init must release the IOMMU group and scheduler correctly or later probe/remove paths will see inconsistent core state.

## Test/Build Signals
Runtime signals include the logged core version and successful platform resource lookup for `pc`, `cna`, and `core`. Failures are surfaced through `dev_err_probe()` messages during probe.
