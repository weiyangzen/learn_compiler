# Research: sources/linux/include/linux/spinlock_api_smp.h

## Purpose
This header provides the SMP and debug-spinlock raw spinlock API layer. It declares or inlines `_raw_spin_*()` operations and composes preemption, IRQ, and bottom-half state changes around the architecture lock operations.

## Important APIs/Data Structures
Important APIs are `_raw_spin_lock()`, `_raw_spin_lock_nested()`, `_raw_spin_lock_nest_lock()`, `_raw_spin_lock_bh()`, `_raw_spin_lock_irq()`, `_raw_spin_lock_irqsave()`, `_raw_spin_trylock()`, `_raw_spin_trylock_irq()`, `_raw_spin_trylock_irqsave()`, `_raw_spin_unlock*()`, and `in_lock_functions()`. It operates on `raw_spinlock_t`.

## Control Flow
When lock-break or debug paths are enabled, the `_raw_*` names are extern declarations implemented out of line. Otherwise they are macros to inline `__raw_*()` helpers. Lock acquisition disables preemption or IRQ/BH state as requested, obtains the raw lock, and applies lockdep/mmiowb handling through `do_raw_spin_lock()`. Failed trylock paths restore the context they disabled.

## Dependencies
It depends on `spinlock.h` internals, `raw_spinlock_t`, lockdep annotations, preemption controls, local IRQ save/restore, bottom-half disable/enable, and architecture raw spin primitives.

## Integration Points
`spinlock.h` includes this header for `CONFIG_SMP` or debug spinlock builds. Regular `spin_lock()` wrappers on non-RT kernels ultimately map onto this raw API.

## Risks
Incorrect context restoration in trylock paths can leave IRQs, BHs, or preemption disabled. Inline-vs-out-of-line config differences can hide instrumentation changes, and callers must not assume trylock failure leaves any lock state acquired.

## Test/Build Signals
Build with SMP, debug spinlocks, lock-break, and lockdep enabled. Runtime signals include lockdep correctness, no preemption count imbalance, no IRQ flag corruption after failed trylocks, and contention tests that exercise inline and out-of-line implementations.
