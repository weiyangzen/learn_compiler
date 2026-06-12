# Research: sources/linux/arch/powerpc/include/asm/spinlock.h

## Purpose
Top-level PowerPC spinlock selector that chooses queued or simple locking implementations and exposes the required memory barrier semantics. The header comment frames it as See include/linux/spinlock.h.

## Important APIs/Data Structures
Key callable entry points include `pv_spinlocks_init`. Important compile-time constants/macros include `__ASM_SPINLOCK_H`, `smp_mb__after_spinlock`. Its direct include surface ties it to `asm/qspinlock.h`, `asm/qrwlock.h`, `asm/simple_spinlock.h`. Lock-word layout and barrier semantics are part of the ABI for surrounding atomic, irq, and paravirtualized locking code, so consumers depend on the exact token and ordering rules.

## Control Flow
Locking control flow is encoded through inline helpers and macros rather than out-of-line functions. Callers test the lock word, spin or yield using the architecture-specific relax paths, enforce the required barriers, and only then enter or leave the critical section.

## Dependencies
Direct include dependencies are `asm/qspinlock.h`, `asm/qrwlock.h`, `asm/simple_spinlock.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_QUEUED_SPINLOCKS`. The locking definitions depend on architecture barrier instructions, per-CPU metadata, and KCSAN/paravirt hooks that participate in the final lock acquisition path.

## Integration Points
Locking and atomic fast paths integrate here directly through inlined code, so the header is consumed by generic spinlock wrappers, irq code, and any paravirtualized yield path.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Locking mistakes tend to surface as hangs, starvation, or memory-ordering bugs that are timing-sensitive and difficult to reproduce.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_QUEUED_SPINLOCKS`. A clean build is necessary but not sufficient; the real signal is absence of lockup or ordering regressions under SMP stress because most behavior is inlined. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `pv_spinlocks_init`.
