# Research: sources/linux/drivers/gpu/drm/scheduler/sched_internal.h

## Purpose

This private header shares internal DRM scheduler declarations between `sched_main.c`, `sched_entity.c`, and `sched_fence.c`. It defines scheduler policy constants, private cross-file function prototypes, and small helpers for accessing entity job queues.

## Important APIs/Data Structures

- `drm_sched_policy` is declared as the global policy selector.
- `DRM_SCHED_POLICY_RR` and `DRM_SCHED_POLICY_FIFO` define round-robin and FIFO entity scheduling modes.
- Private prototypes cover scheduler wakeup, run-queue entity add/remove/update, entity run-queue selection, entity job popping, and scheduler-fence allocation/signaling/freeing.
- Inline helpers `drm_sched_entity_queue_pop()` and `drm_sched_entity_queue_peek()` convert SPSC queue nodes to `struct drm_sched_job`.
- `drm_sched_entity_is_ready()` checks whether an entity has queued work and no active dependency.

## Control Flow

The header has no standalone runtime flow, but its inline helpers participate in the scheduler hot path. Queue peek is used before credit and dependency checks; queue pop removes jobs after dependencies have been resolved. Readiness is used by RR and FIFO run-queue selection to skip entities blocked on dependencies or empty queues.

## Dependencies

This header assumes `drm/gpu_scheduler.h` and SPSC queue definitions have already supplied `struct drm_sched_entity`, `struct drm_sched_job`, `struct drm_sched_rq`, `struct drm_gpu_scheduler`, `struct drm_sched_fence`, `struct dma_fence`, and queue helper declarations. It is intentionally private to the scheduler implementation.

## Integration Points

It is included by all three scheduler implementation files. The prototypes are the internal linkage between entity management, fence management, and main scheduler run-queue logic. The policy constants are also used by the `sched_policy` module parameter implementation.

## Risks

Because these helpers are used on the scheduling fast path, their assumptions matter: `drm_sched_entity_is_ready()` only checks queue count and dependency pointer, not scheduler credits or backend readiness. The SPSC helpers assume queue nodes are embedded in `struct drm_sched_job`. Any public exposure of this header would make internal locking and lifetime assumptions harder to change.

## Test/Build Signals

Build signals include successful compilation of the scheduler objects against the shared prototypes. Runtime confidence comes indirectly from scheduler tests that cover FIFO/RR selection, dependency blocking, empty queues, and job pop/peek ordering.
