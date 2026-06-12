# Research: sources/linux/include/linux/rwlock_api_smp.h

## Purpose
This header declares and optionally inlines SMP/debug raw rwlock APIs implemented by the spinlock core.

## Important APIs/Data Structures
It declares `_raw_read_lock()`, `_raw_write_lock()`, nested write lock, bh/irq/irqsave variants, trylocks, unlock variants, and `_raw_write_trylock_irqsave()`. Inline implementations call `do_raw_*`, lockdep acquire/release hooks, preemption control, IRQ control, and `LOCK_CONTENDED()`.

## Control Flow
Trylocks disable preemption, attempt the raw architecture operation, acquire lockdep state on success, and re-enable preemption on failure. Blocking locks disable preemption or IRQ/bh state as appropriate, acquire lockdep state, and use `LOCK_CONTENDED()` to fall back from trylock to lock. Unlock paths release lockdep state, perform the raw unlock, and restore preemption/IRQ/bh state.

## Dependencies
This file must be included through `spinlock_api_smp.h`. It depends on `rwlock_t`, lockdep, preemption, IRQ/bh helpers, `do_raw_*` operations from `rwlock.h`, and config switches such as `CONFIG_INLINE_*`, `CONFIG_GENERIC_LOCKBREAK`, and `CONFIG_DEBUG_LOCK_ALLOC`.

## Integration Points
The public `read_lock()`/`write_lock()` macros ultimately call these `_raw_*` APIs on SMP or debug builds. Architecture-specific rwlock primitives are wrapped with common lockdep and preemption semantics here.

## Risks
Incorrect inline config combinations can change where functions are emitted. Lockdep assumes interrupts are not re-enabled during acquire in certain configs, which explains the generic-lockbreak conditional. Caller code must match each lock acquire variant with the corresponding unlock variant.

## Test/Build Signals
Build with SMP, lockdep, generic lockbreak, and `CONFIG_INLINE_*` permutations. Runtime validation should watch preemption counts, IRQ state, bh state, lockdep acquire/release pairing, and trylock irqsave failure restoration.
