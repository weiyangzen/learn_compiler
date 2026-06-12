# Research: sources/linux/drivers/gpu/drm/lima/lima_ctx.h

## Purpose
This header defines per-file Lima rendering contexts and the handle manager used by userspace context ioctls.

## Important APIs/Data Structures
`struct lima_ctx` holds a kref, the owning `lima_device`, one `lima_sched_context` per pipe, and debug process metadata. `struct lima_ctx_mgr` wraps a mutex and xarray of context handles. The API covers create/free/get/put and manager init/fini.

## Control Flow
The header has no implementation flow. Runtime flow is create a context, submit jobs referencing its id, get a ref for scheduling, put it when done, and free handles through the manager.

## Dependencies
It includes xarray, task metadata, and `lima_device.h` for pipe count and scheduler types.

## Integration Points
`lima_drv.c` calls context ioctls from DRM file operations. `lima_gem.c` uses context scheduler slots when initializing submitted tasks. `lima_ctx.c` implements the lifecycle.

## Risks
Context ids are per DRM file and protected by the manager lock; misuse without references can race with free. Each context owns scheduler contexts for all pipes, so init/fini must stay synchronized with `lima_pipe_num`.

## Test/Build Signals
Build coverage comes from Lima ioctl and GEM submit paths. Runtime signals include successful `LIMA_CTX_CREATE`, `LIMA_GEM_SUBMIT`, and `LIMA_CTX_FREE` sequences under concurrent file handles.
