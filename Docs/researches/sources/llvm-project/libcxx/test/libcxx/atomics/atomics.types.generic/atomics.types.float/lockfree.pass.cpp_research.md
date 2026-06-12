# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.types.generic/atomics.types.float/lockfree.pass.cpp

## Purpose
Checks that floating-point `std::atomic<T>` lock-free queries agree with libc++ and compiler builtin lock-free predicates.

## Important APIs/Data Structures
Template `test<T>` exercises `std::atomic<T>::is_always_lock_free`, volatile `is_lock_free`, and non-volatile `is_lock_free`; it compares against `__atomic_always_lock_free`, `__cxx_atomic_is_lock_free`, and `std::__cxx_atomic_impl<T>` size.

## Control Flow
`main` invokes `test<float>()` and `test<double>()`; `long double` is noted as a TODO.

## Dependencies
Includes `<atomic>`, `<cassert>`, `<concepts>`, and `test_macros.h`. Requires C++20 and XFAILs targets without 64-bit atomics.

## Integration Points
Integrates public floating atomic APIs with internal representation sizing and compiler lock-free knowledge.

## Risks
Results are target-dependent; the test avoids long double due to an open issue. It assumes builtin lock-free predicates are the reference for libc++ behavior.

## Test/Build Signals
Runtime assertions compare each public result to the expected builtin/internal query.
