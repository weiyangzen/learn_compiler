# Research: sources/linux/drivers/gpu/drm/xe/xe_exec_queue.h

## Purpose
`xe_exec_queue.h` is the public interface for creating, managing, querying, and synchronizing Xe execution queues.

## Important APIs/data structures
It declares creation helpers for direct, class-based, and bind queues; refcount destruction/fini; queue lookup; IOCTL handlers; LR/idle/kill helpers; last-fence and TLB-invalidation fence accessors; run-tick update; HWSP rebase; and LRC accessors. Inline helpers identify parallel queues, PXP queues, multi-queue membership, primary/secondary role, and whether an idle queue can skip suspend.

## Control flow
Inline control flow is limited to kref get/put and predicates over `struct xe_exec_queue` fields. `xe_exec_queue_put()` drives `xe_exec_queue_destroy()` when the final reference is dropped.

## Dependencies
It includes queue types and VM types, and forward-declares DRM/Xe objects used by the function signatures.

## Integration points
Exec IOCTLs, VM bind, fdinfo, backends, PXP, TLB invalidation, and hw-engine group code all use this header as the queue contract.

## Risks
Predicates expose assumptions used by scheduling backends. For example, parallel queues cannot skip suspend, secondary multi-queue properties are restricted elsewhere, and PXP state is encoded as a nonzero type. Last-fence APIs require callers to satisfy lock rules enforced in the implementation.

## Test/build signals
Build signals are widespread include compatibility. Runtime signals are correct refcounted queue teardown, IOCTL dispatch behavior, and lockdep assertions in fence helpers.
