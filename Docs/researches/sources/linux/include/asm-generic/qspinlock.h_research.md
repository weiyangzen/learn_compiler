# Research: sources/linux/include/asm-generic/qspinlock.h

## Purpose
Implements generic queued spinlock operations and fast/slow lock paths around atomic lock words.

## Important APIs/Data Structures
- Inline functions: `queued_spin_is_locked`, `queued_spin_value_unlocked`, `queued_spin_is_contended`, `queued_spin_trylock`, `queued_spin_lock`, `queued_spin_unlock`, `virt_spin_lock`.
- Macros and aliases: `arch_spin_is_locked(l)`, `arch_spin_is_contended(l)`, `arch_spin_value_unlocked(l)`, `arch_spin_lock(l)`, `arch_spin_trylock(l)`, `arch_spin_unlock(l)`.
- Data declarations: 1 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`queued_spin_is_locked()`, `queued_spin_value_unlocked()`, `queued_spin_is_contended()`, `queued_spin_trylock()`, `queued_spin_lock()`, `queued_spin_unlock()`, `virt_spin_lock()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `queued_spin_is_locked`, `queued_spin_lock`, `queued_spin_unlock`, `virt_spin_lock`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<asm-generic/qspinlock_types.h>`, `<linux/atomic.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
