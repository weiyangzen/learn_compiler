# Research: sources/linux/arch/powerpc/include/asm/simple_spinlock_types.h

## Purpose
Raw type definitions and initializers for the simple PowerPC spinlock and rwlock implementation.

## Important APIs/Data Structures
Important compile-time constants/macros include `_ASM_POWERPC_SIMPLE_SPINLOCK_TYPES_H`, `__ARCH_SPIN_LOCK_UNLOCKED`, `__ARCH_RW_LOCK_UNLOCKED`. Lock-word layout and barrier semantics are part of the ABI for surrounding atomic, irq, and paravirtualized locking code, so consumers depend on the exact token and ordering rules.

## Control Flow
Locking control flow is encoded through inline helpers and macros rather than out-of-line functions. Callers test the lock word, spin or yield using the architecture-specific relax paths, enforce the required barriers, and only then enter or leave the critical section.

## Dependencies
The locking definitions depend on architecture barrier instructions, per-CPU metadata, and KCSAN/paravirt hooks that participate in the final lock acquisition path.

## Integration Points
Locking and atomic fast paths integrate here directly through inlined code, so the header is consumed by generic spinlock wrappers, irq code, and any paravirtualized yield path.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Locking mistakes tend to surface as hangs, starvation, or memory-ordering bugs that are timing-sensitive and difficult to reproduce.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. A clean build is necessary but not sufficient; the real signal is absence of lockup or ordering regressions under SMP stress because most behavior is inlined. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
