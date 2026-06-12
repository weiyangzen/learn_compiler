# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.c

## Purpose

This file implements AMDGPU userspace context management. Contexts own scheduler entities per hardware IP/ring, track recent fences and sequence numbers, report reset/RAS/VRAM-lost state, enforce priority permissions, manage stable pstate requests, and aggregate per-hardware-IP execution time.

## Important APIs and Data Structures

- `amdgpu_ctx_ioctl()` implements allocate, free, query, query2, get stable pstate, and set stable pstate operations.
- `amdgpu_ctx_get()` / `amdgpu_ctx_put()` provide refcounted lookup and release from a file-private context manager.
- `amdgpu_ctx_get_entity()` lazily creates and returns a DRM scheduler entity for a hardware IP/ring.
- `amdgpu_ctx_add_fence()` stores a submitted fence in the context ring buffer and returns the userspace sequence handle.
- `amdgpu_ctx_get_fence()` resolves a sequence handle back to a fence.
- `amdgpu_ctx_priority_override()` changes software and hardware scheduler priority for existing entities.
- `amdgpu_ctx_mgr_*()` functions initialize, flush, finalize, and report usage for a context manager.
- `amdgpu_ctx_num_entities[]` defines how many rings/entities each hardware IP supports.

## Control Flow

Allocation reserves an IDR handle, initializes context fields, stores reset/generation/RAS baselines, validates priority permissions, and records the current or inherited stable pstate. Entity creation is lazy: `amdgpu_ctx_get_entity()` validates IP/instance/ring, chooses hardware and DRM scheduler priorities, selects scheduler arrays directly or through XCP selection, disables load balancing for context-retaining video engines, and initializes the DRM scheduler entity.

Command submission uses `amdgpu_ctx_add_fence()` to assign monotonically increasing sequence numbers and store fences in a fixed-size circular fence array. Wait and query paths retrieve fences by sequence, treating too-old fences as already unavailable/signaled. Context query2 compares stored reset counters, VM generation, guilty state, reset-in-progress state, and RAS counters to userspace flags. Freeing removes the IDR handle, destroys scheduler entities, accumulates fence execution time, restores stable pstate if needed, and releases memory.

## Dependencies

The file depends on DRM auth/master checks, DRM scheduler, dma-fence timestamps, AMDGPU scheduler arrays, rings, XCP scheduler selection, VM generation, DPM performance levels, RAS context counters, reset counters, IDR, kref, spinlocks, mutexes, and nospec array-index hardening.

## Integration Points

- `amdgpu_cs.c` obtains contexts, entities, fences, and sequence handles for command submission.
- DRM ioctl dispatch calls `amdgpu_ctx_ioctl()` for userspace context operations.
- Stable pstate integrates with power management through `amdgpu_dpm_force_performance_level()`.
- Reset/RAS reporting integrates with GPU reset counters, VM generation, guilty context state, and RAS delayed counting.
- XCP partitioning can redirect scheduler selection per file-private partition.

## Risks

- Fence arrays are sized by `amdgpu_sched_jobs`; sequence wrap and too-old fence handling must remain consistent with userspace ABI.
- Refcount and IDR locking must prevent contexts from being freed while CS holds references.
- Priority elevation is permission-gated by `CAP_SYS_NICE` or DRM master; relaxing this would expose scheduling control to unprivileged users.
- Stable pstate is single-owner through `adev->pm.stable_pstate_ctx`; incorrect teardown can leave forced performance levels active.
- Entity scheduler selection depends on `hw_ip`, `hw_prio`, XCP state, and scheduler availability.
- The snapshot contains duplicated returns or gotos in a few places, which should be treated as build/review signals before modifying behavior.

## Test and Build Signals

- Compile coverage needs DRM scheduler priority/entity APIs, RAS, DPM, and XCP symbols.
- Runtime tests should cover context alloc/free, invalid priority fallback, high-priority permission rejection/acceptance, entity creation for every HW IP, fence handle wait/get behavior, reset and VRAM-lost query flags, guilty context reporting, stable pstate single-owner behavior, and manager teardown with live contexts.
- GPU scheduler tests and userspace CS tests are the main integration signal.
