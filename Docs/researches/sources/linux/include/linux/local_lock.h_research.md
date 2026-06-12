# Research: sources/linux/include/linux/local_lock.h

## Purpose
Exposes the public per-CPU local lock API. Local locks protect per-CPU data while abstracting differences between non-RT kernels and PREEMPT_RT kernels.

## Important APIs/Data Structures
The public macros include `local_lock_init`, `local_lock`, `local_lock_irq`, `local_lock_irqsave`, `local_unlock`, `local_unlock_irq`, `local_unlock_irqrestore`, `local_trylock_init`, `local_trylock`, `local_trylock_irqsave`, `local_lock_is_locked`, `local_lock_nested_bh`, and `local_unlock_nested_bh`. It also defines guard helpers for scoped locking patterns.

## Control Flow
Each public macro resolves the per-CPU lock instance with `__this_cpu_local_lock()` and delegates to internal implementation macros from `local_lock_internal.h`. IRQ variants disable or save interrupts depending on kernel mode and configuration.

## Dependencies
Includes `linux/local_lock_internal.h`, which supplies the actual type definitions and configuration-specific implementation.

## Integration Points
Used by per-CPU subsystems that need explicit protection across preemption, migration, interrupts, or bottom halves. Guard macros integrate with cleanup-style lock helpers.

## Risks
The API takes a per-CPU lock object, not a regular global lock. Trylock behavior differs on PREEMPT_RT, especially in NMI or hardirq context where acquisition always fails.

## Test/Build Signals
Build coverage should include both PREEMPT_RT and non-RT configurations. Runtime signals include lockdep annotations, correct interrupt restoration, and no migration/preemption violations around per-CPU data.
