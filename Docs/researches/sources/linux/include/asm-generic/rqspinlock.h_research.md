# Research: sources/linux/include/asm-generic/rqspinlock.h

## Purpose
Implements a generic raw queued spinlock wrapper with lockref/MCS-style queueing details.

## Important APIs/Data Structures
- Inline functions: `resilient_virt_spin_lock_enabled`, `resilient_virt_spin_lock`, `grab_held_lock_entry`, `order`, `res_spin_lock`, `res_spin_unlock`.
- Macros and aliases: `RES_DEF_TIMEOUT`, `RES_NR_HELD`, `res_spin_lock(lock)`, `raw_res_spin_lock_init(lock)`, `raw_res_spin_lock_init(lock)`, `raw_res_spin_lock(lock)`, `raw_res_spin_unlock(lock)`, `raw_res_spin_lock_irqsave(lock, flags)`, `raw_res_spin_unlock_irqrestore(lock, flags)`.
- Data declarations: struct `rqspinlock`, struct `bpf_res_spin_lock`, struct `qspinlock`, struct `qspinlock`, struct `rqspinlock`, struct `rqspinlock_held`, struct `rqspinlock_held`, struct `rqspinlock_held`, 2 typedef declaration(s), 2 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`resilient_virt_spin_lock_enabled()`, `resilient_virt_spin_lock()`, `grab_held_lock_entry()`, `order()`, `res_spin_lock()`, `res_spin_unlock()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_QUEUED_SPINLOCKS`. Architecture-provided symbols can short-circuit defaults through guards such as `resilient_virt_spin_lock`, `resilient_virt_spin_lock_enabled`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/types.h>`, `<vdso/time64.h>`, `<linux/percpu.h>`, `<asm/qspinlock.h>`.
- Configuration symbols: `CONFIG_QUEUED_SPINLOCKS`.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_QUEUED_SPINLOCKS`.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
