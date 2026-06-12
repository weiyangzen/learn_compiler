# Research: sources/linux/include/linux/file_ref.h

## Purpose
This header defines the file-specific reference counter used for `struct file` lifetime management.

## Important APIs/Data Structures
`file_ref_t` wraps an atomic long or atomic64 counter depending on word size. Constants define one-ref, maximum, saturation, released, dead, and no-ref zones. APIs include `file_ref_init`, `file_ref_get`, `file_ref_inc`, `file_ref_put`, `file_ref_put_close`, `file_ref_read`, `__file_ref_read_raw`, and the slow path `__file_ref_put`.

## Control Flow
References are stored as count-minus-one. Gets increment with full ordering and fail in negative/dead zones. Puts decrement under a preemption guard and invoke `__file_ref_put()` for last-reference or special-zone handling. `file_ref_put_close()` optimizes the expected final close case.

## Dependencies
It depends on atomics, preemption guards, and kernel types.

## Integration Points
`struct file` reference management uses this counter in close, fget/fput, RCU-safe file cache reuse, and leak/debug accounting.

## Risks
The saturation/dead-zone arithmetic is subtle and tied to `SLAB_TYPESAFE_BY_RCU`. Incorrect direct counter manipulation can resurrect or corrupt reused file objects.

## Test/Build Signals
Build signals include VFS file lifetime code. Runtime signals include fget/fput races, close-heavy workloads, refcount saturation tests, and RCU slab reuse stress.
