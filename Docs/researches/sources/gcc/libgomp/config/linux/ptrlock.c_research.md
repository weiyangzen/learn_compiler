# Research: sources/gcc/libgomp/config/linux/ptrlock.c

## Purpose
Implements the Linux futex-backed slow path for `gomp_ptrlock_t`, a pointer-sized one-time publication lock.

## Important APIs/Data Structures
- `gomp_ptrlock_get_slow` waits until a published pointer replaces sentinel states.
- `gomp_ptrlock_set_slow` wakes all waiters after publication.
- The pointer lock uses sentinel values `1` and `2` to represent ownership and waiting.

## Control Flow
- `gomp_ptrlock_get_slow` first tries to change `1` to `2` to mark waiter presence.
- It then derives an `int *` view of the lock storage for futex operations, adjusting for big-endian layouts.
- The function waits while the low word equals `2`, then issues an acquire load of the full pointer.
- `gomp_ptrlock_set_slow` computes the same futex address and wakes all waiters with `INT_MAX`.

## Dependencies
- Includes `<endian.h>`, `<limits.h>`, and `wait.h`.
- Relies on the alignment guarantee that valid pointers do not use sentinel low values.

## Integration Points
- Serves `gomp_ptrlock_get`/`gomp_ptrlock_set` from `ptrlock.h`.
- Used for lazily initialized shared objects such as work-share pointers inside libgomp.

## Risks
- Endianness handling is critical because futexes operate on a 32-bit lane inside a pointer-sized object.
- The alignment assumption must hold on all supported Linux targets.
- Publishing `NULL` is explicitly invalid and would collide with the state machine.

## Test/Build Signals
- Successful builds on 32-bit and 64-bit big-/little-endian targets are meaningful here.
- Concurrency tests for lazy initialization would catch missed wakeups or bad pointer publication.
