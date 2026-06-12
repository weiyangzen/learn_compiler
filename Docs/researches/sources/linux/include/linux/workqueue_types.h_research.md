# Research: sources/linux/include/linux/workqueue_types.h

## Purpose
This header contains the minimal core type declarations for workqueues. It defines `struct workqueue_struct` as opaque, the work callback type, the delayed work timer function declaration, and `struct work_struct`.

## Important APIs/data structures
- `struct workqueue_struct` is forward-declared as the opaque workqueue handle.
- `typedef void (*work_func_t)(struct work_struct *work)` defines work item callbacks.
- `delayed_work_timer_fn()` is declared for delayed work timers.
- `struct work_struct` stores packed atomic data, list entry, callback function, and optional lockdep map.

## Control flow
There is no independent runtime flow. `workqueue.h` and implementation code initialize `work_struct`, queue it, and worker context invokes `func(work)`. Delayed work timers call `delayed_work_timer_fn()` to queue the embedded work item.

## Dependencies
It depends on atomic types, lockdep types, timer types, and base kernel types. It intentionally avoids pulling in the full workqueue API.

## Integration points
Headers that only need to embed or reference work items can include this lighter type header. Full behavior is supplied by `workqueue.h` and workqueue implementation files.

## Risks
Callers must not manipulate `work_struct.data` or list entries directly unless they are workqueue internals. Including only this header is insufficient for initializers and queueing APIs. Lockdep field presence changes with configuration.

## Test/build signals
Build signals include successful compilation of structures embedding `work_struct` without full workqueue dependencies. Runtime behavior is validated through the full workqueue API rather than this type-only header.
