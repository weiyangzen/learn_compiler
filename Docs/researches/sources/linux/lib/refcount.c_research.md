# Research: sources/linux/lib/refcount.c

## Purpose
This file provides out-of-line helpers for hardened `refcount_t` operations. These helpers enforce saturation and safe decrement-to-zero patterns around locks.

## Important APIs/Data Structures
Exported functions are `refcount_warn_saturate()`, `refcount_dec_if_one()`, `refcount_dec_not_one()`, `refcount_dec_and_mutex_lock()`, `refcount_dec_and_lock()`, and `refcount_dec_and_lock_irqsave()`. The important state is `refcount_t`, backed by an atomic counter, and saturation value `REFCOUNT_SATURATED`.

## Control Flow
`refcount_warn_saturate()` sets the counter to saturated and emits a warning based on the saturation reason. `refcount_dec_if_one()` performs a release cmpxchg from 1 to 0. `refcount_dec_not_one()` decrements unless the count is one, saturated, or underflowing. The lock helpers first try to decrement non-final references without locking; if the count may be final, they acquire the mutex or spinlock, call `refcount_dec_and_test()`, and return with the lock held only when the final decrement succeeds.

## Dependencies
The file depends on mutexes, spinlocks, atomic/refcount headers, warning infrastructure, and release/control-dependency memory-ordering contracts from the refcount API.

## Integration Points
These helpers are used by kernel objects that need safe final-reference teardown under a lock. The warning helper is called by inline refcount operations when misuse or overflow is detected.

## Risks
Saturation intentionally leaks references to avoid wraparound and use-after-free. Callers of the lock helpers must release the lock only when the function returns true. The helpers provide specific memory ordering, not arbitrary full barriers, so callers must follow refcount API lifetime rules.

## Test/Build Signals
No local standalone test is included. Build coverage comes from exported symbol users and inline refcount code. Runtime misuse signals are `WARN_ONCE()` messages such as addition on zero, underflow, or decrement leak.

