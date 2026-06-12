# Research: sources/linux/drivers/gpu/drm/lima/lima_gp.c

## Purpose
This file implements the Mali geometry processor hardware block and its Lima scheduler-pipe callbacks.

## Important APIs/Data Structures
Local `gp_write`/`gp_read` access GP registers. The IRQ handler decodes command-list completion, PLBU out-of-memory, and errors. Scheduler callbacks validate GP frames, run tasks, finish with async soft reset, handle errors/MMU errors, recover heap exhaustion, and mask IRQs. A shared `kmem_cache` backs GP task allocations.

## Control Flow
Init prints GP version, soft-resets hardware, registers a shared IRQ, and stores GP version. Pipe init creates a usercopy task slab sized for `drm_lima_gp_frame`, records frame size, and installs scheduler callbacks. Task run updates heap allocation end if a heap BO matches the PLBU allocation start VA, waits for pending soft reset, writes frame registers, updates PLBU allocation, and starts VS/PLBU commands. IRQ marks done on command-list completion or error. Recover grows heap if the failed size equals heap size, updates PLBU allocation start/end, unmasks IRQs, and resumes.

## Dependencies
It depends on Linux IRQ/polling/slab/device APIs, DRM Lima GP UAPI frame layout, Lima register constants, GEM heap allocation, VM VA lookup, and scheduler pipe APIs.

## Integration Points
`lima_device.c` initializes the GP IP and GP pipe. `lima_drv.c` validates userspace frame size against `pipe->frame_size`, and `lima_gem.c` queues tasks into the scheduler context.

## Risks
Heap recovery assumes one matching heap BO and exact failure-size semantics. Soft reset is asynchronous between jobs, so all task runs must wait before programming registers. Non-PLBU errors mark the current task unrecoverable and force hard reset.

## Test/Build Signals
Build validates UAPI frame and register constants. Runtime signals include GP version logging, successful GP submits, IRQ task completion, soft reset completion, and PLBU heap growth recovery.
