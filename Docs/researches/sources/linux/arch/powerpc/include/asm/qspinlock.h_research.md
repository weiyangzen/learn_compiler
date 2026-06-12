# Research: sources/linux/arch/powerpc/include/asm/qspinlock.h

## Purpose
Implements the PowerPC queued spinlock fast path and the architecture mapping from generic spinlock operations onto the PPC qspinlock layout and slowpath entry.

## Important APIs/data structures
The header defines tuning constants for EH hints, trylock stealing, speculation barriers, and optional `miso` usage, then exports inline helpers such as `queued_spin_is_locked()`, `queued_spin_is_contended()`, `queued_spin_encode_locked_val()`, `queued_spin_trylock()`, `queued_spin_lock()`, and `queued_spin_unlock()`. It also declares `queued_spin_lock_slowpath()` and maps the generic `arch_spin_*` API onto these helpers.

## Control flow
The fast path tries to acquire the lock with `lwarx`/`stwcx.` in either no-steal or steal mode, depending on the compile-time policy. If acquisition fails, `queued_spin_lock()` falls into `queued_spin_lock_slowpath()`, where the queueing logic lives out of line. Unlock uses a release-store to clear the `locked` field and may optionally emit `miso`.

## Dependencies
It depends on compiler barriers, the PowerPC qspinlock word layout from `qspinlock_types.h`, paravirtual spinlock infrastructure, and architecture-specific acquire/release barrier macros. PPC64 versus PPC32 changes the EH hint behavior.

## Integration points
This file is the architecture backend for Linux queued spinlocks on PowerPC and is therefore exercised by almost every contended lock in the kernel. Optional paravirtual initialization also links it into PV spinlock support when configured.

## Risks
Locking code is correctness-critical, and this implementation deliberately allows trylock stealing, which changes fairness and queue semantics. The inline assembly, memory barriers, and lock-word encoding must all agree with the slowpath and with the bit layout in `qspinlock_types.h`, or the result is system-wide deadlock or data corruption.

## Test/build signals
Build confidence comes from successful compilation across PPC32, PPC64, and paravirt/non-paravirt configurations. Runtime validation requires stable locking under contention, expected locktorture behavior, and no regressions in fairness or forward progress across different CPU counts.
