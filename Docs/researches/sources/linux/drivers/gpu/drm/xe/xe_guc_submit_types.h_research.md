# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_submit_types.h

## Purpose
`xe_guc_submit_types.h` defines GuC submission data layouts shared between the submission implementation and diagnostic code. It captures the GuC scheduler workqueue format, parallel submission scratch memory, and exec queue snapshot structure.

## Important APIs/Data Structures
- Workqueue constants define GuC WQ status values, WQ item types, masks for type/length/GuC ID/ring tail, and the fixed `PARALLEL_SCRATCH_SIZE`, `WQ_SIZE`, and `WQ_OFFSET`.
- `struct guc_sched_wq_desc` is the packed scheduler workqueue descriptor with head, tail, error offset, status, and reserved space.
- `struct sync_semaphore` is cacheline-sized and used for parallel submission go/join synchronization.
- `struct guc_submit_parallel_scratch` lays out the shared scratch page: descriptor, go semaphore, per-engine join semaphores, padding, and WQ storage.
- `struct xe_guc_submit_exec_queue_snapshot` stores queue identity, scheduling properties, LRC snapshots, GuC workqueue state, parallel scratch state, and multi-queue metadata.

## Control Flow
- The C implementation fills the parallel scratch when registering/submitting parallel queues and reads it during snapshot capture.
- Workqueue item append logic relies on the masks and WQ layout to encode GuC ID, ring tail, type, and length.
- Snapshot capture populates this structure during crash/debug collection, then print/free routines consume it later.

## Dependencies
- Includes `xe_hw_engine_types.h` for engine class and maximum engine instance constants.
- Uses `MAX_FENCE_NAME_LEN`, LRC snapshot pointers, and engine class values referenced by the submission implementation.

## Integration Points
- The scratch layout is shared with GuC firmware expectations, so field ordering, cacheline sizing, and offsets are ABI-sensitive.
- Snapshot data integrates with devcoredump and debug print paths declared in `xe_guc_submit.h`.
- WQ masks are consumed by GuC submission code when building workqueue entries.

## Risks
- Packed and offset-sensitive structures must not drift from firmware ABI expectations.
- `unused` sizing depends on `XE_HW_ENGINE_MAX_INSTANCE`; changes to engine counts can affect scratch layout.
- Snapshot fields mirror live queue state, so readers must tolerate partially captured or reset-time values.

## Test/Build Signals
- Compile-time coverage should catch layout expression errors and missing type definitions.
- Runtime signals include successful parallel queue registration/submission, correct WQ wrap behavior, and meaningful devcoredump output for GuC queues.
