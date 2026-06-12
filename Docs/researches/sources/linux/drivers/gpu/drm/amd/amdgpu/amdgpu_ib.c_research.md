# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ib.c

## Purpose
`amdgpu_ib.c` implements common Indirect Buffer allocation, scheduling, pool management, ring self-tests, and debugfs reporting. IBs hold GPU commands in GPU-accessible memory; rings fetch and execute those command buffers.

## Important APIs/Data Structures
- `amdgpu_ib_get` allocates IB backing memory from the selected SA pool, sets CPU pointer, flags, and GPU address for non-VM IBs.
- `amdgpu_ib_free` frees the SA BO after an optional fence.
- `amdgpu_ib_schedule` emits one or more IBs to a ring with VM flushes, synchronization, context control, shadow state, secure frame control, HDP synchronization, fences, and ring commit.
- `amdgpu_ib_pool_init` and `amdgpu_ib_pool_fini` create/destroy delayed, immediate, and direct SA pools.
- `amdgpu_ib_ring_tests` runs `test_ib` on ready rings and disables failing non-primary rings.
- `amdgpu_debugfs_sa_init` exposes SA pool debug information.

## Control Flow
Scheduling validates IB count, job/VM state, ring readiness, and secure submission support. It allocates ring space based on frame and IB packet sizes, determines whether a context switch or pipeline sync is needed, emits VM flushes for jobs, begins IB emission, optionally emits memory sync, wave limits, graphics shadow setup, conditional execution state, HDP flush/invalidate, context control, secure frame control transitions, user fences, hardware fences, switch buffers, and final ring commit. For ring tests, each ready ring with a `test_ib` callback is tested with timeouts adjusted for SR-IOV runtime, multimedia engines, and XGMI.

## Dependencies
The file includes DRM AMDGPU UAPI, `amdgpu.h`, `atom.h`, and `amdgpu_trace.h`. It depends on AMDGPU ring function tables, scheduler entities/jobs, VM flush logic, SA BO allocator, dma fences, HDP helpers, secure submission flags, tracepoints, debugfs, and power/reset state.

## Integration Points
Command submission, VM updates, kernel jobs, ring tests, and reset recovery all rely on IB scheduling. VMID assignment from `amdgpu_ids.c` feeds `AMDGPU_JOB_GET_VMID(job)`. Ring implementations provide packet emission callbacks. Debugfs integrates with DRM minor debugfs root.

## Risks
`amdgpu_ib_schedule` has many optional callbacks and must preserve ring packet ordering; misplaced HDP or fence emission can break coherency or completion tracking. Secure frame-control transitions must match per-IB flags. Jobless ring tests allocate a fence directly and must free on errors. Failing a primary GFX ring disables acceleration, while other ring failures only mark those schedulers not ready.

## Test/Build Signals
Runtime signals include IB pool initialization, successful ring IB tests, fence completion, trace events for pipe syncs, and debugfs `amdgpu_sa_info`. Build signals include all ring callback members and SA manager APIs matching the common scheduler flow.
