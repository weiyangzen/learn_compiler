# Research: sources/linux/arch/xtensa/include/asm/spinlock.h

## Purpose
- Selects Xtensa's queued spinlock and rwlock backends and defines the post-spinlock memory barrier contract.

## Important APIs/Data Structures
- Includes `asm/qspinlock.h` and `asm/qrwlock.h` and defines `smp_mb__after_spinlock()`.

## Control Flow
- There is no local lock implementation here; it wires the architecture into the generic queued-lock infrastructure and preserves the expected barrier semantics.

## Dependencies
- Depends on `asm/barrier.h` plus the queued-spinlock headers.

## Integration Points
- Used by all generic Linux locking code that includes `asm/spinlock.h` on Xtensa.

## Risks
- Barrier semantics after lock acquisition are subtle; changing them can create system-wide ordering bugs that only reproduce under SMP contention.

## Test/Build Signals
- Build signal is successful lock primitive compilation across SMP configs.
