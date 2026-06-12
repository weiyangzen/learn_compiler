# Research: sources/linux/drivers/gpu/drm/xe/xe_execlist_types.h

## Purpose
`xe_execlist_types.h` defines the state used by the execlist submission backend.

## Important APIs/data structures
`struct xe_execlist_port` stores the hardware engine, spinlock, priority active lists, last software context ID, currently running execlist queue, IRQ-failure timer, and kernel idle LRC. `struct xe_execlist_exec_queue` stores the parent exec queue, DRM scheduler, scheduler entity, port, first-run state, async destroy work, active priority, and active-list link.

## Control flow
The file is declarative. Runtime code uses the port active lists as priority queues and the `running_exl` pointer to decide whether to load a new LRC descriptor or idle the port.

## Dependencies
It includes Linux list, spinlock, workqueue, and `xe_exec_queue_types.h`. It forward-declares hardware engine and execlist queue types.

## Integration points
`xe_execlist.c` allocates and fills these structures. `struct xe_exec_queue` has a backend union member pointing to `struct xe_execlist_exec_queue`.

## Risks
Active list membership and `active_priority` must remain synchronized under the port lock. Async destruction must not race IRQ/timer handlers. The kernel idle LRC must outlive port activity.

## Test/build signals
Build coverage validates structure fields used by the backend. Runtime signals include active queue scheduling by priority and clean async queue teardown.
