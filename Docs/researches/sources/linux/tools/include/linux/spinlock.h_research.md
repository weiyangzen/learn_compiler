# Research: sources/linux/tools/include/linux/spinlock.h

## Purpose

`spinlock.h` maps Linux spinlock APIs onto `pthread_mutex_t` for tools builds. It provides source compatibility for code that needs mutual exclusion but does not run in kernel interrupt context.

## Important APIs/Data Structures

`spinlock_t` and `arch_spinlock_t` are aliases for `pthread_mutex_t`. The file defines `DEFINE_SPINLOCK()`, `__SPIN_LOCK_UNLOCKED()`, `spin_lock_init()`, `spin_lock()`, `spin_unlock()`, bottom-half and IRQ variants, irqsave/irqrestore variants, `arch_spin_lock()`, `arch_spin_unlock()`, and `arch_spin_is_locked()`.

## Control Flow

All lock acquisition and release paths delegate to pthread mutex lock/unlock. IRQ and bottom-half variants ignore interrupt state. `spin_lock_irqsave()` stores no real flags and only casts the flags variable to void.

## Dependencies

The header includes `<pthread.h>` and `<stdbool.h>`, and consumers may need pthread linkage.

## Integration Points

It integrates Linux data structures and tools implementations that expect spinlock naming. It is suitable for host process mutual exclusion around shared structures such as caches or maps.

## Risks

Pthread mutexes can sleep and do not model kernel spinlocks, interrupt disabling, bottom-half exclusion, lockdep nesting, or true `arch_spin_is_locked()` semantics. The current `arch_spin_is_locked()` always returns true, so it is only a stub.

## Test/Build Signals

Signals include compile/link success with pthreads and concurrency tests proving mutual exclusion in the calling code. Tests must not assume IRQ-save semantics or reliable locked-state probing from this shim.
