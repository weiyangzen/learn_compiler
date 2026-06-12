# Research: sources/linux/drivers/gpu/drm/xe/xe_sched_job_types.h

## Purpose
Defines Xe scheduler job data structures.

## Important APIs/Data Structures
- `struct xe_job_ptrs` stores per-LRC preallocated fences, fence-chain nodes, batch address, and recorded ring head.
- `struct xe_sched_job` embeds `drm_sched_job` and stores queue, refcount, completion fence, user fence, seqno, migration flush flags, timestamps, ring-op flags, replay flags, and flexible per-instance pointer array.
- `struct xe_sched_job_snapshot` stores captured batch addresses for diagnostics.

## Control Flow
No functions are present; fields are filled by scheduler job creation/arming and consumed by ring ops and diagnostics.

## Dependencies
Includes Linux kref and DRM GPU scheduler types. Forward-declares exec queue and fence types.

## Integration Points
Shared by scheduler implementation, ring emission, VM/migration code, and debug capture.

## Risks
The flexible array size depends on queue width or migration behavior; allocation must match all later accesses. Fence ownership comments are important because fences must not back-reference jobs unsafely.

## Test/Build Signals
Compiler coverage verifies field users. Runtime validation comes from normal, parallel, and migration job submission.
