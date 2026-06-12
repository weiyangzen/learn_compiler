# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.h

## Purpose

This header defines AMDGPU context and context-manager data structures and declares the context APIs used by command submission, ioctl handling, scheduler integration, and accounting paths.

## Important APIs and Data Structures

- `AMDGPU_MAX_ENTITY_NUM` bounds the per-hardware-IP entity slots.
- `struct amdgpu_ctx_entity` wraps a DRM scheduler entity, hardware IP ID, next sequence number, and flexible array of recent fences.
- `struct amdgpu_ctx` stores refcounting, fence-ring locking, reset/generation/RAS state, priorities, stable pstate, guilty flag, preamble state, manager pointer, and per-IP entity pointers.
- `struct amdgpu_ctx_mgr` owns the device pointer, lock, IDR of context handles, and accumulated time per hardware IP.
- Public APIs cover context lookup/release, entity lookup, fence add/get, priority validation/override, ioctl dispatch, previous-fence waiting, manager lifecycle, flushing, and usage accounting.

## Control Flow

The header itself is declarative. Runtime flow is: initialize a manager for a file-private object, allocate contexts through the ioctl, lazily create entities as submissions target HW IPs, add fences on submission, query or wait on fences/reset state, and finally flush/finalize all entities during file/device teardown.

## Dependencies

It includes Linux time/types and `amdgpu_ring.h` for hardware IP constants. It relies on DRM device/file, AMDGPU file-private, DMA fence, and DRM scheduler types from surrounding includes.

## Integration Points

- Command submission uses `amdgpu_ctx_get_entity()`, `amdgpu_ctx_add_fence()`, `amdgpu_ctx_get_fence()`, and `amdgpu_ctx_wait_prev_fence()`.
- DRM ioctl dispatch uses `amdgpu_ctx_ioctl()`.
- Device/file-private setup uses `amdgpu_ctx_mgr_init()` and teardown uses `amdgpu_ctx_mgr_fini()`.
- Usage accounting paths consume `amdgpu_ctx_mgr_usage()`.

## Risks

- Flexible fence arrays require allocation with the correct `amdgpu_sched_jobs` length.
- `entities[AMDGPU_HW_IP_NUM][AMDGPU_MAX_ENTITY_NUM]` assumes per-IP entity counts never exceed the fixed maximum.
- Context lifetime crosses ioctl, scheduler, and file teardown paths, so reference ownership must be explicit.

## Test and Build Signals

- Build failures indicate drift in HW IP constants, DRM scheduler types, or context function signatures.
- Runtime validation comes from CS ioctl tests, context ioctl tests, and teardown tests with active scheduler entities.
- Accounting tests can compare manager usage before and after submitted fences complete.
