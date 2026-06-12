# Research: sources/linux/include/linux/srcutiny.h

## Purpose
This header defines the Tiny SRCU implementation data structure and inline helpers for small uniprocessor or minimal configurations.

## Important APIs/Data Structures
The key data structure is `struct srcu_struct`, containing a read lock count, a size/state field, a lock, callback queue state, work and IRQ-work objects, and optional lockdep map. APIs and macros include `DEFINE_SRCU()`, `DEFINE_STATIC_SRCU()`, fast/updown aliases, `synchronize_srcu()`, `srcu_drive_gp()`, `srcu_tiny_irq_work()`, `__srcu_read_lock()`, `__srcu_read_unlock()`, and stubs for fast counter-pointer helpers.

## Control Flow
Static initialization sets counters, lock, callback head, work, and IRQ-work state. `__srcu_read_lock()` increments a single shared reader count and returns index zero. Unlock decrements the same count. Fast and fast-updown helpers collapse to the normal Tiny SRCU path because Tiny SRCU does not maintain the tree/per-CPU counter model.

## Dependencies
It depends on spinlocks, workqueues, IRQ work, RCU head/callback structures, and lockdep state when enabled.

## Integration Points
`srcu.h` includes this file under `CONFIG_TINY_SRCU`. It supplies implementation-specific storage and primitive operations behind the common public SRCU wrappers.

## Risks
Tiny SRCU lacks the scalable per-CPU tree design, so it is inappropriate for large SMP-style workloads. API aliases can make fast SRCU calls compile, but they do not provide the same implementation characteristics as Tree SRCU.

## Test/Build Signals
Signals include `CONFIG_TINY_SRCU` builds, simple nested reader tests, callback/grace-period progress through work and IRQ work, and confirmation that fast/updown public wrappers still compile against Tiny SRCU aliases.
