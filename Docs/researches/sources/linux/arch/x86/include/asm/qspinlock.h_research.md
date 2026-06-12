# Research: sources/linux/arch/x86/include/asm/qspinlock.h

## Purpose
Provides a thin wrapper/ABI header for x86 locking primitives. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `queued_fetch_set_pending_acquire`, `native_pv_lock_init`
- Notable macros/constants: `_ASM_X86_QSPINLOCK_H`, `_Q_PENDING_LOOPS`, `queued_fetch_set_pending_acquire`

## Control Flow
Inline helpers like `queued_fetch_set_pending_acquire`, `native_pv_lock_init` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_QSPINLOCK_H`, `_Q_PENDING_LOOPS`, `queued_fetch_set_pending_acquire` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/jump_label.h`, `asm/cpufeature.h`, `asm-generic/qspinlock_types.h`, `asm/paravirt.h`, `asm/rmwcc.h`, `asm/paravirt-spinlock.h`, `asm-generic/qspinlock.h`

## Integration Points
- Specializes generic kernel infrastructure by layering x86-specific constants or inline behavior on top of `asm-generic` primitives.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere qspinlock.h is included.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
