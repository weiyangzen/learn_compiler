# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_exec_queue_types.h

## Purpose
Defines GuC-specific per-exec-queue state attached to `struct xe_exec_queue`.

## Important APIs/Data Structures
- `struct xe_guc_exec_queue` contains scheduler state, scheduler entity, static scheduler messages, asynchronous destroy work, GuC context ID, WQI head/tail indices, suspend synchronization, and migration-recovery flags.
- `MAX_STATIC_MSG_TYPE` defines the fixed count of preallocated static scheduler messages.

## Control Flow
The header has no executable code. The fields describe lifecycle phases handled elsewhere: scheduler operation, queue suspend/resume, destroy work, GuC ID allocation, and VF post-migration cleanup/suspend/resume recovery.

## Dependencies
Includes Linux spinlock and workqueue headers, plus Xe GPU scheduler types. It forward declares `struct dma_fence` and `struct xe_exec_queue`.

## Integration Points
Included by GuC submission, preemption fence, capture, TLB invalidation, and scheduler-related code that needs the GuC-specific queue extension. The `id` field ties queues to GuC ID manager allocation.

## Risks
Several fields are synchronization-sensitive: `state` is atomic, `suspend_wait` coordinates blocking waiters, and `destroy_async` defers destruction. Incorrect ordering around migration recovery flags could leave VF queues in the wrong cleanup or resume state.

## Test/Build Signals
Build coverage comes from all GuC submission users. Runtime validation depends on exec queue lifecycle tests, scheduler suspend/resume paths, preemption fence behavior, and SR-IOV migration recovery.
