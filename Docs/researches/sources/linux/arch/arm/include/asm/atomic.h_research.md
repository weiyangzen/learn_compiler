# Research: sources/linux/arch/arm/include/asm/atomic.h

## Purpose
Implements ARM-specific `atomic_t` and, when needed, `atomic64_t` primitives using either ldrex/strex sequences or pre-ARMv6 IRQ-disabled fallbacks.

## Important APIs/data structures
- Basic accessors `arch_atomic_read()` and `arch_atomic_set()`.
- Macro-generated arithmetic/bitwise operations for add/sub/and/andnot/or/xor, plus `_return` and `fetch_` forms.
- Compare/exchange helpers `arch_atomic_cmpxchg_relaxed()`, `arch_atomic_fetch_add_unless()`.
- `atomic64_t` definition and 64-bit helpers when `CONFIG_GENERIC_ATOMIC64` is absent, including `arch_atomic64_cmpxchg_relaxed()`, `arch_atomic64_xchg_relaxed()`, `arch_atomic64_dec_if_positive()`, and `arch_atomic64_fetch_add_unless()`.

## Control flow
On ARMv6+ the macros emit retry loops around `ldrex/strex` or `ldrexd/strexd`, with explicit `prefetchw()` and memory-order wrappers supplied by the generic atomic framework. On pre-ARMv6, operations are serialized by disabling local IRQs. Some compound operations insert `smp_mb()` before and after the retry loop to preserve required ordering semantics.

## Dependencies
Depends on `asm/barrier.h` for ordering, `asm/cmpxchg.h` for exchange primitives, and generic Linux atomic typing/macros. The 64-bit implementation has a special `CONFIG_ARM_LPAE` read/set fast path using `ldrd/strd`.

## Integration points
This header supplies the architecture backend for the kernel’s generic atomic API on ARM32. Callers see the standard `atomic_*` interfaces through higher-level generic headers.

## Risks
Atomic correctness is architecture-critical: broken retry loops or missing barriers would corrupt locking, refcounting, and scheduler state globally. The pre-ARMv6 fallback is explicitly UP-only. The 64-bit paths have multiple configuration-dependent implementations, increasing maintenance risk.

## Test/build signals
Build signal is successful expansion under the target ARM architecture level. Runtime validation is indirect and broad: essentially every subsystem using atomics depends on these helpers behaving correctly.
