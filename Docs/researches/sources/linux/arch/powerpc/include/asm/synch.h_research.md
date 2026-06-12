# Research: sources/linux/arch/powerpc/include/asm/synch.h

## Purpose
Low-level synchronization primitives and barrier instruction wrappers used by atomic and locking code. The header comment frames it as POWER9, POWER10 need a cp_abort after tlbiel to ensure the copy is invalidated correctly. If this is not done, the paste can take data from the physical address that was translated at copy time.

## Important APIs/Data Structures
Key callable entry points include `do_lwsync_fixups`, `eieio`, `__volatile__`, `isync`, `ppc_after_tlbiel_barrier`, `volatile`, `tlbie`, `START_LWSYNC_SECTION`. Important compile-time constants/macros include `_ASM_POWERPC_SYNCH_H`, `LWSYNC`, `__PPC_ACQUIRE_BARRIER`, `PPC_ACQUIRE_BARRIER`, `PPC_RELEASE_BARRIER`, `PPC_ATOMIC_ENTRY_BARRIER`, `PPC_ATOMIC_EXIT_BARRIER`. Its direct include surface ties it to `asm/cputable.h`, `asm/feature-fixups.h`, `asm/ppc-opcode.h`. Lock-word layout and barrier semantics are part of the ABI for surrounding atomic, irq, and paravirtualized locking code, so consumers depend on the exact token and ordering rules.

## Control Flow
Locking control flow is encoded through inline helpers and macros rather than out-of-line functions. Callers test the lock word, spin or yield using the architecture-specific relax paths, enforce the required barriers, and only then enter or leave the critical section.

## Dependencies
Direct include dependencies are `asm/cputable.h`, `asm/feature-fixups.h`, `asm/ppc-opcode.h`. Conditional compilation is visibly shaped by `CONFIG_BOOKE`, `CONFIG_PPC_E500`, `CONFIG_SMP`. The locking definitions depend on architecture barrier instructions, per-CPU metadata, and KCSAN/paravirt hooks that participate in the final lock acquisition path.

## Integration Points
Locking and atomic fast paths integrate here directly through inlined code, so the header is consumed by generic spinlock wrappers, irq code, and any paravirtualized yield path.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Locking mistakes tend to surface as hangs, starvation, or memory-ordering bugs that are timing-sensitive and difficult to reproduce.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_BOOKE`, `CONFIG_PPC_E500`, `CONFIG_SMP`. A clean build is necessary but not sufficient; the real signal is absence of lockup or ordering regressions under SMP stress because most behavior is inlined. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `do_lwsync_fixups`, `eieio`, `__volatile__`, `isync`.
