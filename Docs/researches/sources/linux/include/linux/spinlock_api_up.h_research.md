# Research: sources/linux/include/linux/spinlock_api_up.h

## Purpose
This header implements the raw spinlock and rwlock API for uniprocessor non-debug builds. Because there is no real CPU contention, operations reduce to preemption, IRQ, and bottom-half context management plus lockdep-style acquire/release annotations.

## Important APIs/Data Structures
It defines `_raw_spin_lock*()`, `_raw_read_lock*()`, `_raw_write_lock*()`, `_raw_spin_trylock*()`, `_raw_read_trylock()`, `_raw_write_trylock*()`, and corresponding unlock macros. The APIs still use `raw_spinlock_t` and `rwlock_t`, but most lock state is compiled away.

## Control Flow
Lock macros acquire annotation state and disable preemption, BHs, or IRQs depending on the variant. Trylock variants always succeed after performing the matching context changes. Unlock macros release annotations and reenable the context that the lock variant disabled.

## Dependencies
It depends on preemption helpers, IRQ flag helpers, bottom-half helpers, sparse/lock annotations, and the UP raw lock types selected earlier by `spinlock.h`.

## Integration Points
`spinlock.h` includes this file when neither SMP nor debug spinlocks require the SMP API layer. It allows common kernel code to use the same spinlock API on UP builds without real atomic lock instructions.

## Risks
The absence of real locking can hide races that only exist on SMP. Conversely, the preemption and IRQ side effects remain meaningful, so callers still need balanced lock/unlock pairs and correct IRQ-save flag handling.

## Test/Build Signals
The relevant build signal is UP without debug spinlocks. Runtime and static-analysis signals are preemption count balance, IRQ state restoration, sparse lock annotations, and successful compilation of shared spin/rwlock users under UP configuration.
