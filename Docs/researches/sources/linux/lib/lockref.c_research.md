# Research: sources/linux/lib/lockref.c

## Purpose
This file implements combined spinlock/reference-count operations for `struct lockref`, using an optimistic cmpxchg fast path when supported and falling back to locking.

## Important APIs/Data Structures
- `CMPXCHG_LOOP` attempts lockless updates of the packed lock/count word under `USE_CMPXCHG_LOCKREF`.
- `lockref_get()` increments a live reference unconditionally.
- `lockref_get_not_zero()` increments only when the count is positive.
- `lockref_put_return()` decrements and returns the new count or `-1` when it cannot use the fast path.
- `lockref_put_or_lock()` decrements unless count is too low, in which case it returns with the spinlock held.
- `lockref_mark_dead()` sets a negative dead count; `lockref_get_not_dead()` increments only if not dead.

## Control Flow
- Each operation first tries a bounded cmpxchg loop while the embedded spinlock appears unlocked.
- If the cmpxchg path succeeds, the function returns without taking the spinlock.
- Fallback paths take `lockref->lock`, inspect/update `count`, and release the lock except for `lockref_put_or_lock()` when it intentionally returns locked.
- Dead state is represented by a negative count and must be set while the lock is already held.

## Dependencies
- Includes export and lockref headers.
- Depends on architecture support for packed spinlock/count cmpxchg when `USE_CMPXCHG_LOCKREF` is true, otherwise on normal spinlocks.

## Integration Points
- Used by kernel object caches and filesystems that need fast refcount transitions paired with object locking.
- Exports symbols for modules that embed `struct lockref`.

## Risks
- The packed cmpxchg path assumes an exact 8-byte representation and unlocked spinlock value semantics.
- Callers must honor `lockref_put_or_lock()` ownership: a false return means the lock remains held.
- Reference count zero/dead transitions are subtle; misuse can resurrect freed objects or leak references.

## Test/Build Signals
- Build signal: `BUILD_BUG_ON(sizeof(old) != 8)` passes on cmpxchg-enabled configurations.
- Runtime signal: stress tests show correct get/put behavior under contention with no negative-count surprises except deliberate dead marking.
