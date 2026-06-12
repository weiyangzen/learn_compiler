# Research: sources/linux/drivers/gpu/drm/lima/lima_pp.c

## Purpose
This file implements Mali pixel processor hardware handling, PP broadcast IRQ handling, render task dispatch, reset/error recovery, and PP scheduler-pipe setup.

## Important APIs/Data Structures
Local `pp_write`/`pp_read` access PP registers. IRQ handlers cover individual PP cores and Mali-450 broadcast mode. Scheduler callbacks validate PP frames, run Mali-400 or Mali-450 jobs, finish with async soft reset, process errors/MMU errors, and mask IRQs. A shared `kmem_cache` backs PP task objects sized by GPU generation.

## Control Flow
Init prints version, soft-resets each PP, registers IRQ, and stores PP version. Broadcast init registers a shared IRQ for the broadcast PP. Task validation checks `num_pp` and Mali-450 padding. Task run either configures DLBU/broadcast, writes one shared frame, sets per-core stack/frame addresses, and starts broadcast rendering, or loops over individual PP cores and starts each one. IRQ completion decrements `pipe->task` until all requested PP cores finish. Errors mask interrupts and hard-reset PP cores; broadcast errors also reset bcast.

## Dependencies
It depends on Linux IRQ/IO/slab/device APIs, DRM Lima PP UAPI frames, Lima register constants, DLBU and bcast helpers, VM constants, and scheduler pipe APIs.

## Integration Points
`lima_device.c` initializes individual PP IPs, broadcast PP, and PP pipe topology. `lima_drv.c` routes submit ioctls to this pipe. `lima_dlbu.c` and `lima_bcast.c` are used for Mali-450 multi-PP task execution.

## Risks
Completion accounting relies on `atomic_t task` matching submitted `num_pp`. Broadcast IRQ scans processors and may mark completion based on inactive status even if no interrupt bit is set. Frame format and size differ between Mali-400 and Mali-450, so userspace/kernel ABI mismatch would corrupt programming.

## Test/Build Signals
Build validates UAPI frames and register constants. Runtime signals include PP version logs, successful single and multi-PP rendering, broadcast/DLBU jobs on Mali-450, IRQ completion for all PP cores, and hard-reset recovery after errors.
