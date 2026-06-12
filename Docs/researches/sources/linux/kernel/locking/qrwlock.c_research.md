# Research: sources/linux/kernel/locking/qrwlock.c

## Purpose
Provides slow paths for queued read/write locks, handling reader and writer contention around the compact qrwlock state.

## Important APIs/Data Structures
- Exports `queued_read_lock_slowpath()` and `queued_write_lock_slowpath()`.
- Operates on `struct qrwlock`, especially `cnts` reader/writer bits and `wait_lock` queue serialization.
- Uses `_QR_BIAS`, `_QW_LOCKED`, and `_QW_WAITING` from qrwlock definitions in included public/architecture headers.

## Control Flow
- A contended reader in interrupt context spins until the writer locked bit clears, avoiding queueing.
- A normal contended reader subtracts its optimistic reader bias, takes `wait_lock`, restores the bias, waits until no writer is locked, then releases the queue lock.
- A writer takes `wait_lock`, directly acquires if `cnts` is zero, otherwise sets `_QW_WAITING` and waits until only the waiting flag remains, then atomically converts it to locked.
- Contention begin/end tracepoints wrap both slow paths.

## Dependencies
- Depends on SMP atomics, architecture spinlocks, hardirq state, spinlock definitions, and lock tracepoints.
- Public fast paths are provided by qrwlock headers and call into this file only on contention.

## Integration Points
- Architecture qrwlock implementations use these exported slow paths for shared/exclusive raw locking.
- Interrupt-context reader handling integrates with hardirq/NMI constraints by avoiding queued waiting.
- Tracepoints mark read versus write spin contention.

## Risks
- Reader interrupt path can spin without queueing; if writer ownership is prolonged, interrupt latency can grow.
- Writer fairness relies on `wait_lock` and `_QW_WAITING`; incorrect bit transitions can admit readers while a writer should be next.
- Atomic acquire semantics are needed before entering read/write critical sections.

## Test/Build Signals
- Build on architectures selecting queued rwlocks.
- Stress read/write contention, especially interrupt-context read locking.
- Lock contention tracepoints and lockup detectors are useful runtime signals.
