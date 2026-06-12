# Research: sources/linux/arch/x86/include/asm/qspinlock_paravirt.h

## Purpose
Provides a thin wrapper/ABI header for x86 locking primitives. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `__pv_queued_spin_unlock`
- Notable macros/constants: `__ASM_QSPINLOCK_PARAVIRT_H`, `__pv_queued_spin_unlock`, `PV_UNLOCK_ASM`

## Control Flow
The header exposes entry points such as `__pv_queued_spin_unlock` that other x86 code calls as part of its runtime path. Macro definitions such as `__ASM_QSPINLOCK_PARAVIRT_H`, `__pv_queued_spin_unlock`, `PV_UNLOCK_ASM` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/ibt.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `__pv_queued_spin_unlock`.

## Risks
- Risk is mostly contractual: even small declaration changes can break downstream users that are not visible in this file alone.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere qspinlock_paravirt.h is included.
- Link/build signal: providers and callers of `__pv_queued_spin_unlock` must still agree on prototypes and calling convention.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
