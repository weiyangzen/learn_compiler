# Research: sources/linux/include/asm-generic/futex.h

## Purpose
Implements generic futex atomic operations in user memory, including arithmetic/logic operations and compare-exchange fallbacks.

## Important APIs/Data Structures
- Inline functions: `preempt_disable`, `futex_atomic_cmpxchg_inatomic_local`.
- Macros and aliases: `futex_atomic_cmpxchg_inatomic(uval, uaddr, oldval, newval)`, `arch_futex_atomic_op_inuser(op, oparg, oval, uaddr)`.

## Control Flow
Callers enter through the inline helpers (`preempt_disable()`, `futex_atomic_cmpxchg_inatomic_local()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_SMP`. Architecture-provided symbols can short-circuit defaults through guards such as `CONFIG_SMP`, `futex_atomic_cmpxchg_inatomic`. Error paths are encoded as negative errno-style values where the fallback cannot complete the requested architecture operation. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing. User-memory paths are fault-aware and return kernel errno values instead of assuming the access succeeds.

## Dependencies
- Includes: `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`.
- Configuration symbols: `CONFIG_SMP`.

## Integration Points
It participates in ABI-facing entry or user-memory paths, so type sizes and fault handling are part of the contract. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_SMP`.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
