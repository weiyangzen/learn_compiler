# Research: sources/linux/include/linux/rcuref.h

## Purpose
This header defines inline operations for `rcuref_t`, a reference counter designed for RCU-protected object lifetime management. It allows lockless reference acquisition while tolerating races around final release through saturation and dead-state zones.

## Important APIs/Data Structures
State constants include `RCUREF_ONEREF`, `RCUREF_MAXREF`, `RCUREF_SATURATED`, `RCUREF_RELEASED`, `RCUREF_DEAD`, and `RCUREF_NOREF`. Public helpers are `rcuref_init()`, `rcuref_read()`, `rcuref_is_dead()`, `rcuref_get()`, `rcuref_put_rcusafe()`, and `rcuref_put()`. Slow paths are external: `rcuref_get_slowpath()` and `rcuref_put_slowpath()`.

## Control Flow
Initialization stores `cnt - 1` in the atomic counter. Fast-path get unconditionally increments and succeeds if the resulting signed value is not negative; saturation and dead-zone cases go to the slow path. Put unconditionally decrements with release ordering and returns false while the count remains nonnegative; negative values go to the slow path to decide whether the object is released. `rcuref_put()` disables preemption around the RCU-safe helper.

## Dependencies
The header depends on atomic operations, preemption control, lockdep RCU assertions, and `rcupdate.h`. The actual `rcuref_t` type is provided outside this header, while slow-path behavior lives in the implementation source.

## Integration Points
It is intended for RCU-protected objects where readers may acquire references after lockless lookup. It integrates with RCU read-side locking, atomic contexts, and object teardown code that schedules deconstruction only when `rcuref_put*()` returns true.

## Risks
`rcuref_put_rcusafe()` must be used only where no concurrent grace period can free the object while the slow path resolves races. `rcuref_read()` returning zero does not by itself prove teardown is safe. Calling code must honor the no-ordering get contract and provide object-stability ordering through RCU or another mechanism.

## Test/Build Signals
Build coverage requires the `rcuref_t` type and slow-path implementations. Useful runtime signals are lockdep warnings for suspicious `rcuref_put_rcusafe()` use, saturation/dead-state race tests, and object lifetime stress under concurrent get/put and RCU grace periods.
