# Research: sources/gcc/libstdc++-v3/config/cpu/generic/atomicity_builtins/atomicity.h

## Purpose
Implements libstdc++'s low-level atomic add primitives using compiler `__atomic` builtins for targets that provide them.

## Important APIs/Data Structures
Defines `__gnu_cxx::__exchange_and_add` returning the prior `_Atomic_word` value, and `__gnu_cxx::__atomic_add` for fire-and-forget increments/decrements. Both use `__ATOMIC_ACQ_REL` ordering.

## Control Flow
Both functions are thin wrappers. `__exchange_and_add` directly calls `__atomic_fetch_add` and returns its previous-value result; `__atomic_add` calls the same builtin and ignores the return value.

## Dependencies
Depends on `<bits/atomic_word.h>` and compiler support for the GNU `__atomic` builtin family.

## Integration Points
Included by `ext/atomicity.h` when configure decides the target has usable compiler atomics. It underpins reference counting in shared ownership types and legacy copy-on-write internals.

## Risks
Semantics are delegated to compiler builtins, so toolchain correctness matters more than source complexity. The chosen acquire-release ordering is stronger than relaxed refcount updates but must still match libstdc++'s concurrency assumptions.

## Test/Build Signals
Build signal: selected by configure on targets with builtin atomic support. Test signal: multithreaded reference-count and string/shared_ptr stress tests are the practical proof points.
