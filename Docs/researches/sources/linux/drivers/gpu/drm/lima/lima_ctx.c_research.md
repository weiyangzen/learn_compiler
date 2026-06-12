# Research: sources/linux/drivers/gpu/drm/lima/lima_ctx.c

## Purpose
This file implements per-DRM-file Lima context allocation, lookup, reference counting, and destruction.

## Important APIs/Data Structures
It manages `struct lima_ctx` objects containing scheduler contexts for each GPU pipe and debug process metadata. `struct lima_ctx_mgr` uses a mutex plus xarray for handle allocation and lookup. APIs are `lima_ctx_create`, `lima_ctx_free`, `lima_ctx_get`, `lima_ctx_put`, `lima_ctx_mgr_init`, and `lima_ctx_mgr_fini`.

## Control Flow
Create allocates a context, initializes one scheduler context per pipe, stores it in the manager xarray with a 32-bit id, and records current pid/name. Free erases the id under lock and drops a ref. Get loads the context under lock and increments its kref. Final release tears down all scheduler contexts and frees memory. Manager fini walks remaining handles, drops refs, destroys the xarray, and destroys the mutex.

## Dependencies
It depends on Linux pid/task helpers, slab allocation, xarray, kref, and scheduler context helpers declared through `lima_device.h`.

## Integration Points
`lima_drv.c` exposes create/free ioctls and initializes/finalizes the manager on DRM file open/postclose. `lima_gem.c` uses `lima_ctx_get` during submit to bind tasks to scheduler contexts.

## Risks
Create error unwinding depends on the loop index being positioned at the first failed pipe; scheduler init changes could make this fragile. Context lifetime correctness depends on every submit path balancing `lima_ctx_get` with `lima_ctx_put`.

## Test/Build Signals
Build validates scheduler context API use. Runtime signals include repeated create/free cycles, submits racing with free, and file close cleaning all remaining contexts without leaks.
