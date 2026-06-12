# Research: sources/linux/include/linux/kref.h

## Purpose
This header provides a small wrapper around `refcount_t` for object lifetime management with standardized get/put/release patterns.

## Important APIs/Data Structures
`struct kref` contains a `refcount_t`. `KREF_INIT()`, `kref_init()`, `kref_read()`, `kref_get()`, `kref_put()`, `kref_put_mutex()`, `kref_put_lock()`, and `kref_get_unless_zero()` implement initialization, increment, decrement-with-release, lock-assisted final put, and conditional acquisition.

## Control Flow
Objects embed `struct kref`; creation initializes it, users call `kref_get()` before sharing, and `kref_put()` drops references and invokes the release callback when the count reaches zero. Mutex/spinlock variants help safely drop the last reference while holding or reacquiring external synchronization.

## Dependencies
It depends on refcount APIs, spinlocks, mutexes, and kernel warning annotations.

## Integration Points
Kref is used by kobjects, klists, and many driver/core objects that need robust reference-counted lifetime.

## Risks
The release callback must free or finalize the containing object exactly once. `kref_get()` on a zero-count object is invalid; use `kref_get_unless_zero()` for lookup races. Lock variants must match the object's lifetime locking protocol.

## Test/Build Signals
Tests should cover normal final release, conditional get races, put under mutex/spinlock, refcount saturation warnings, and container release callback correctness.
