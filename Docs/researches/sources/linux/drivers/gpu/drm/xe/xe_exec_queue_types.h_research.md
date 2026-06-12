# Research: sources/linux/drivers/gpu/drm/xe/xe_exec_queue_types.h

## Purpose
`xe_exec_queue_types.h` defines the core data model for Xe execution queues, multi-queue groups, priorities, and backend queue operations.

## Important APIs/data structures
Important definitions include `enum xe_exec_queue_priority`, `enum xe_multi_queue_priority`, `struct xe_exec_queue_group`, `struct xe_exec_queue`, and `struct xe_exec_queue_ops`. `struct xe_exec_queue` carries file/GT/HWE/VM references, logical mask, name, width, MSI-X/fence IRQ info, last fences, flags, backend-specific state, multi-queue metadata, scheduler properties, LR preemption-fence data, TLB invalidation dependency schedulers, VM/PXP links, user-fence syncobj, replay state, backend ops, ring ops, DRM scheduler entity, job count, group links, LRC lookup lock, and flexible LRC array.

## Control flow
The file is declarative. Runtime flow in `xe_exec_queue.c`, GuC, and execlist backends follows the function pointers in `struct xe_exec_queue_ops` for init, kill, fini, destroy, scheduling property updates, suspend/resume, reset status, and active checks.

## Dependencies
It includes Linux kref, DRM GPU scheduler, Xe GPU scheduler types, hardware engine types, hardware fence types, and LRC types. It forward-declares syncobj, GT, GuC/execlist backend queues, hardware engine, and VM.

## Integration points
Every queue user shares this structure: exec submission, VM bind, scheduler backends, fdinfo accounting, PXP, TLB invalidation, SR-IOV migration fixups, and multi-queue grouping.

## Risks
This is a high-blast-radius type header. Flexible-array allocation must match `width`. Lock ownership varies by field: VM locks, mode semaphores, spinlocks, and group list locks protect different members. Backend union members must match the active backend.

## Test/build signals
Compile coverage is broad across submission backends. Runtime signals are correct queue creation/fini, multi-queue group behavior, scheduler callbacks, and fence lifetime under lockdep.
