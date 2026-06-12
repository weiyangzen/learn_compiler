# Research: sources/linux/include/asm-generic/qspinlock_types.h

## Purpose
Defines the generic queued spinlock storage layout, pending/locked bit masks, and initializer.

## Important APIs/Data Structures
- Macros and aliases: `__ARCH_SPIN_LOCK_UNLOCKED`, `_Q_SET_MASK(type)`, `_Q_LOCKED_OFFSET`, `_Q_LOCKED_BITS`, `_Q_LOCKED_MASK`, `_Q_PENDING_OFFSET`, `_Q_PENDING_BITS`, `_Q_PENDING_BITS`, `_Q_PENDING_MASK`, `_Q_TAIL_IDX_OFFSET`, `_Q_TAIL_IDX_BITS`, `_Q_TAIL_IDX_MASK`, `_Q_TAIL_CPU_OFFSET`, `_Q_TAIL_CPU_BITS`, `_Q_TAIL_CPU_MASK`, `_Q_TAIL_OFFSET`, `_Q_TAIL_MASK`, `_Q_LOCKED_VAL`, and 1 more.
- Data declarations: struct `qspinlock`, 1 typedef declaration(s).

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_NR_CPUS`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/types.h>`.
- Configuration symbols: `CONFIG_NR_CPUS`.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_NR_CPUS`.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
