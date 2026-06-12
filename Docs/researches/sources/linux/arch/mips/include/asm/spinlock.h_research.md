# Research: sources/linux/arch/mips/include/asm/spinlock.h

## Purpose
This header wires MIPS into the generic queued-spinlock and queued-rwlock implementations, with one architecture-specific queued-spin unlock helper.

## Important APIs/Data Structures
The key API is the inline `queued_spin_unlock(struct qspinlock *lock)`, which calls `mmiowb()` and then performs `smp_store_release(&lock->locked, 0)`. The header also includes `asm-generic/qspinlock_types.h`, `asm/qspinlock.h`, and `asm/qrwlock.h`, effectively selecting the rest of the lock implementation for the architecture.

## Control Flow
The only executable control flow is the unlock fast path: issue an MMIO write barrier, then release the lock byte with release semantics. The macro alias `#define queued_spin_unlock queued_spin_unlock` ensures the architecture override is selected over any generic fallback.

## Dependencies
It depends on `<asm/processor.h>` for the architecture environment and on the generic queued-spinlock type definition. The actual lock acquire paths and rwlock behavior live in the included `asm/qspinlock.h` and `asm/qrwlock.h`.

## Integration Points
Core kernel locking integrates through this header on MIPS. The explicit `mmiowb()` makes it part of the architecture contract for MMIO ordering when releasing queued spinlocks.

## Risks
Locking headers are tiny but critical. Omitting or misplacing the MMIO barrier could break device-driver ordering assumptions, while incorrect memory ordering on the store-release would break lock semantics under concurrency.

## Test/Build Signals
Build signal: successful compilation of generic locking code against the MIPS override. Runtime signals are correct lock behavior under SMP contention and preservation of MMIO ordering guarantees around lock release.
