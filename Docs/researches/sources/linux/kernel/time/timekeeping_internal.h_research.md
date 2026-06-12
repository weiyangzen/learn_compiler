# Research: sources/linux/kernel/time/timekeeping_internal.h

## Purpose
`timekeeping_internal.h` collects private helpers shared by timekeeping implementation files. It defines debug hooks, a safe clocksource delta helper, lock wrappers for serializing VDSO-adjacent updates, and the NTP-facing seconds accessor.

## Important APIs/Data Structures
- `DECLARE_PER_CPU(timekeeping_mg_floor_swaps)`: debug counter declaration under `CONFIG_DEBUG_FS`.
- `timekeeping_inc_mg_floor_swaps()`: inline counter increment, or no-op when debugfs support is absent.
- `tk_debug_account_sleep_time()`: debug sleep accounting declaration, or no-op macro when unavailable.
- `clocksource_delta(u64 now, u64 last, u64 mask, u64 max_delta)`: masked cycle-delta helper that returns zero for suspiciously large deltas.
- `timekeeper_lock_irqsave()` and `timekeeper_unlock_irqrestore()`: semi-public serialization helpers.
- `ktime_get_ntp_seconds()`: NTP-specific seconds accessor.

## Control Flow
The debug helpers compile either to real declarations/increments or to no-ops based on `CONFIG_DEBUG_FS`. `clocksource_delta()` computes `(now - last) & mask`, then suppresses results greater than `max_delta` to prevent backwards or invalid clocksource motion from advancing time.

## Dependencies
The header depends on clocksource, spinlock, and time type definitions. It is guarded by `_TIMEKEEPING_INTERNAL_H`.

## Integration Points
- `timekeeping.c` uses `clocksource_delta()` in forward and advance paths, and uses the debug hooks for multigrain and suspend accounting.
- `timekeeping_debug.c` provides the debug implementations.
- NTP internals call `ktime_get_ntp_seconds()` while holding the timekeeper lock.
- VDSO or adjacent internal code can use the exported lock/unlock wrappers for serialization around non-timekeeper updates.

## Risks
- Returning zero from `clocksource_delta()` is intentionally conservative, but it can mask faulty clocksource behavior and produce stalled time until a later valid read.
- Debug no-op macros mean instrumentation-dependent code must not rely on side effects when `CONFIG_DEBUG_FS` is disabled.
- The lock wrappers expose core timekeeper locking outside `timekeeping.c`; misuse can create deadlocks or interrupt-state bugs.

## Test/Build Signals
- Build with and without `CONFIG_DEBUG_FS`.
- Exercise clocksource wrap and invalid-delta cases through timekeeping tests or clocksource fault injection.
- Lockdep coverage is useful for callers of `timekeeper_lock_irqsave()` and `timekeeper_unlock_irqrestore()`.
