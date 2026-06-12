# Research: sources/linux/drivers/gpu/drm/lima/lima_gp.h

## Purpose
This header declares support for the Mali geometry processor IP and its scheduler pipe.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and `struct lima_device`, then exposes IP lifecycle functions `lima_gp_resume`, `lima_gp_suspend`, `lima_gp_init`, `lima_gp_fini` and pipe lifecycle functions `lima_gp_pipe_init`, `lima_gp_pipe_fini`.

## Control Flow
The implementation initializes the GP hardware, registers IRQs, creates the GP task slab, installs scheduler callbacks, runs GP command streams, and resets/recover tasks on errors.

## Dependencies
It depends on Lima device/IP and scheduler types through C users.

## Integration Points
`lima_device.c` uses this API in its IP descriptor table and GP pipe setup. `lima_drv.c` submit ioctl selects the GP pipe based on UAPI pipe id.

## Risks
The GP path is tied to frame-size validation and heap recovery semantics. Scheduler callbacks must be installed before any userspace submit can target the pipe.

## Test/Build Signals
Build validates declarations against `lima_gp.c`. Runtime signals include valid GP frame submission, IRQ completion, soft reset after jobs, and heap out-of-memory recovery.
