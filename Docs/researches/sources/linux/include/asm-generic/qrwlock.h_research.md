# Research: sources/linux/include/asm-generic/qrwlock.h

## Purpose
Implements generic queued read/write lock operations using atomic counters and queued spinlock slow paths.

## Important APIs/Data Structures
- Inline functions: `queued_read_trylock`, `queued_write_trylock`, `queued_read_lock`, `queued_write_lock`, `queued_read_unlock`, `queued_write_unlock`, `queued_rwlock_is_contended`.
- Macros and aliases: `_QW_WAITING`, `_QW_LOCKED`, `_QW_WMASK`, `_QR_SHIFT`, `_QR_BIAS`, `arch_read_lock(l)`, `arch_write_lock(l)`, `arch_read_trylock(l)`, `arch_write_trylock(l)`, `arch_read_unlock(l)`, `arch_write_unlock(l)`, `arch_rwlock_is_contended(l)`.
- Data declarations: 2 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`queued_read_trylock()`, `queued_write_trylock()`, `queued_read_lock()`, `queued_write_lock()`, `queued_read_unlock()`, `queued_write_unlock()`, `queued_rwlock_is_contended()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/atomic.h>`, `<asm/barrier.h>`, `<asm/processor.h>`, `<asm-generic/qrwlock_types.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
