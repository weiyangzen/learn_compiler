# Research: sources/linux/drivers/gpu/drm/xe/xe_ring_ops_types.h

## Purpose
Defines the ring ops callback table and maximum emitted job size constants.

## Important APIs/Data Structures
- `MAX_JOB_SIZE_DW` and `MAX_JOB_SIZE_BYTES` bound command emission buffers.
- `struct xe_ring_ops` contains `emit_job` and optional `emit_aux_table_inv` callbacks.

## Control Flow
No executable code is present; the callbacks are populated by `xe_ring_ops.c`.

## Dependencies
Includes Linux types and forward-declares `xe_gt` and `xe_sched_job`.

## Integration Points
Consumed by hardware engine structures and scheduler emission paths.

## Risks
If command emission grows beyond `MAX_JOB_SIZE_DW`, stack command arrays in `xe_ring_ops.c` can overflow unless assertions catch it.

## Test/Build Signals
Build coverage verifies callback signatures and constant use; runtime assertions validate emitted command length.
