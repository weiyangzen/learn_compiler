# Research: sources/linux/arch/powerpc/include/asm/simple_spinlock.h

## Purpose
Non-queued PowerPC spinlock and rwlock implementation with architecture-specific yielding and memory-ordering rules. The header comment frames it as Simple spin lock operations Rework to support virtual processors Type of int is used as a full 64b word is not necessary.

## Important APIs/Data Structures
Key callable entry points include `Copyright`, `arch_spin_is_locked`, `__arch_spin_trylock`, `__volatile__`, `arch_spin_trylock`, `processors`, `splpar_rw_yield`, `splpar_spin_yield`. Important compile-time constants/macros include `_ASM_POWERPC_SIMPLE_SPINLOCK_H`, `LOCK_TOKEN`, `__DO_SIGN_EXTEND`, `WRLOCK_TOKEN`, `arch_spin_relax`, `arch_read_relax`, `arch_write_relax`. Its direct include surface ties it to `linux/irqflags.h`, `linux/kcsan-checks.h`, `asm/paravirt.h`, `asm/paca.h`, `asm/synch.h`, `asm/ppc-opcode.h`. Lock-word layout and barrier semantics are part of the ABI for surrounding atomic, irq, and paravirtualized locking code, so consumers depend on the exact token and ordering rules.

## Control Flow
Locking control flow is encoded through inline helpers and macros rather than out-of-line functions. Callers test the lock word, spin or yield using the architecture-specific relax paths, enforce the required barriers, and only then enter or leave the critical section.

## Dependencies
Direct include dependencies are `linux/irqflags.h`, `linux/kcsan-checks.h`, `asm/paravirt.h`, `asm/paca.h`, `asm/synch.h`, `asm/ppc-opcode.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_PPC_SPLPAR`. The locking definitions depend on architecture barrier instructions, per-CPU metadata, and KCSAN/paravirt hooks that participate in the final lock acquisition path.

## Integration Points
Locking and atomic fast paths integrate here directly through inlined code, so the header is consumed by generic spinlock wrappers, irq code, and any paravirtualized yield path.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Locking mistakes tend to surface as hangs, starvation, or memory-ordering bugs that are timing-sensitive and difficult to reproduce.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_PPC_SPLPAR`. A clean build is necessary but not sufficient; the real signal is absence of lockup or ordering regressions under SMP stress because most behavior is inlined. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `Copyright`, `arch_spin_is_locked`, `__arch_spin_trylock`, `__volatile__`.
