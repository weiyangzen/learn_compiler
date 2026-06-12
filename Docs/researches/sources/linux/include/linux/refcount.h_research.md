# Research: sources/linux/include/linux/refcount.h

## Purpose
This header implements the main `refcount_t` API, a safer alternative to raw `atomic_t` for object reference counts. It prevents wraparound by saturating and warning on overflow, underflow, and likely use-after-free patterns.

## Important APIs/Data Structures
Constants include `REFCOUNT_INIT(n)`, `REFCOUNT_MAX`, and `REFCOUNT_SATURATED`. `enum refcount_saturation_type` classifies warning causes. APIs include `refcount_set()`, `refcount_set_release()`, `refcount_read()`, add/inc variants, not-zero acquire variants, `refcount_sub_and_test()`, `refcount_dec_and_test()`, `refcount_dec()`, and external helpers such as `refcount_dec_if_one()`, `refcount_dec_not_one()`, and lock-taking decrement helpers.

## Control Flow
Increment operations are mostly relaxed and rely on the caller already having object-stability ordering. Not-zero acquisition uses compare-exchange loops to avoid resurrecting zero. Decrement operations use release ordering, and successful final decrements add acquire ordering before object free. Invalid transitions call `refcount_warn_saturate()` and push the counter into saturated leak-safe behavior.

## Dependencies
The header depends on atomic operations, compiler annotations, limits, spinlock types, mutex declaration, and `refcount_t` from `refcount_types.h`.

## Integration Points
It is used throughout kernel object lifetime management where wrapping atomic counters would be dangerous. Lock helpers integrate final put with mutex or spinlock acquisition for teardown paths.

## Risks
`refcount_inc()` must not be used to acquire a reference from a potentially zero count; callers need not-zero variants for that. The relaxed increment contract requires independent lifetime protection such as an existing reference, lock, or RCU lookup. Saturation prevents exploitation but can intentionally leak to preserve safety.

## Test/Build Signals
Build signals include users compiling against only the sanctioned refcount operations. Runtime signals include saturation warnings for underflow/overflow/UAF tests, KUnit or LKDTM refcount checks, and correct final-free behavior under concurrent increments and decrements.
