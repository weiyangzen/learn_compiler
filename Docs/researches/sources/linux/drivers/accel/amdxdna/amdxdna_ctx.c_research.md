# Research: sources/linux/drivers/accel/amdxdna/amdxdna_ctx.c

## Purpose
- Implements AMD XDNA client hardware-context lifecycle, command payload inspection, scheduler-job setup, and the DRM IOCTL entry points for create, destroy, configure, and submit operations.

## Important APIs/Data Structures
- Context lifecycle: `amdxdna_drm_create_hwctx_ioctl()`, `amdxdna_drm_destroy_hwctx_ioctl()`, `amdxdna_hwctx_remove_all()`, `amdxdna_hwctx_walk()`.
- Command helpers: `amdxdna_cmd_get_payload()`, `amdxdna_cmd_get_cu_idx()`, `amdxdna_cmd_set_error()`.
- Submission path: `amdxdna_cmd_submit()`, `amdxdna_drm_submit_cmd_ioctl()`, `amdxdna_sched_job_cleanup()`.
- Internal synchronization and completion types: `struct amdxdna_fence`, `struct amdxdna_sched_job`, `struct amdxdna_hwctx`.

## Control Flow
- Hardware-context creation copies QoS from userspace, initializes device-specific state through `ops->hwctx_init`, allocates a cyclic handle in the client xarray, and returns both handle and sync object.
- Destruction erases the xarray entry under `dev_lock` and frees the context only after `synchronize_srcu()` guarantees no concurrent submit path still holds a read-side reference.
- Command submission looks up the command BO and argument BOs, pins shmem buffers if needed, runtime-resumes the device, enters SRCU, resolves the target hardware context, creates a fence, then delegates actual queue submission to the device backend `ops->cmd_submit`.
- Cleanup paths release PM references, BO references, and fences after the device-side scheduler signals completion.

## Dependencies
- Depends on BO management in `amdxdna_gem.c`, PM glue in `amdxdna_pm.c`, and device-specific context or command backends supplied through `xdna->dev_info->ops`.
- Uses xarrays, SRCU, DMA fences, DRM file or ioctl infrastructure, and tracepoints.

## Integration Points
- This file is the generic middle layer between the AMD XDNA DRM PCI driver and the AIE2-specific execution backend.
- Query code in `aie2_pci.c` walks the hardware contexts created and owned here.

## Risks
- Correctness depends on the SRCU lifetime rules: freeing a context too early would race submissions, but failing to erase or synchronize would leak contexts and scheduler resources.
- BO pinning and PM reference management are split across multiple helpers, so early-return paths are easy to get wrong.

## Test/Build Signals
- Build signals: linkage against device-specific `hwctx_*` and `cmd_submit` hooks, fence operations, and tracepoints.
- Runtime signals: stable create or destroy semantics under concurrent submit load, correct command payload parsing, and no leaked PM references after job completion.
