# Research: sources/linux/lib/objpool.c

## Purpose
`objpool.c` initializes and tears down a per-CPU ring-array object pool intended for lockless multi-producer/multi-consumer object reuse.

## Important APIs/Data Structures
- `struct objpool_head` stores pool capacity, object size, per-CPU slot pointers, object count, refcount, callbacks, and allocation flags.
- `struct objpool_slot` stores per-CPU ring metadata and entries.
- Public APIs are `objpool_init()`, `objpool_free()`, `objpool_drop()`, and `objpool_fini()`.
- Optional callbacks initialize each object and release pool-level private state.

## Control Flow
Initialization validates counts and object size, aligns the object size, rounds capacity to a power of two, allocates a slot pointer array, then creates one combined slot-plus-object allocation per possible CPU. Objects are distributed across possible CPUs, optionally initialized by the caller callback, and pushed into each slot ring. Finalization pops unused objects, drops references, and frees the pool once all checked-out objects are dropped.

## Dependencies
The code depends on `linux/objpool.h` for pop/push primitives and structures, vmalloc/kmalloc allocation, refcounting, CPU masks, node-aware allocation, and GFP flags.

## Integration Points
Callers initialize a pool, pop objects through inline helpers in the public header, either return them or call `objpool_drop()`, and eventually call `objpool_fini()`. The release callback lets embedding code clean up auxiliary state after all objects are gone.

## Risks
The initialization path can leak already allocated slots if `objpool_init_percpu_slot()` fails after earlier CPUs were initialized, because error cleanup depends on the outer caller. Pointer arithmetic on `void *` relies on compiler extensions common in the kernel. Callers must respect the lifetime/refcount model or free the pool while objects remain in use.

## Test/Build Signals
Builds should cover both vmalloc and kmalloc fallback paths. Tests should validate object distribution, init callback failure handling, pop/drop/fini refcount behavior, and use with `GFP_ATOMIC` where vmalloc is skipped.

