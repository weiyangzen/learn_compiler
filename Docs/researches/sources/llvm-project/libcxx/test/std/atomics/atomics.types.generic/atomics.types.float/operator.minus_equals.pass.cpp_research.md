# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/atomics.types.float/operator.minus_equals.pass.cpp

## Purpose
This libc++ floating-point atomics test checks floating-point `operator-=` semantics and ordering helper paths.

## Important APIs/Data Structures
- Primary API: `atomic<T>::operator-=`.
- The concrete specializations are `std::atomic<float>` and `std::atomic<double>` in runtime tests, with `long double` covered only where the source explicitly instantiates it.
- Concepts or static assertions check noexcept-ness, return types, and volatile overload participation relative to `is_always_lock_free`.
- Commented synopsis entries in the source include: floating-point-type operator-=(floating-point-type) volatile noexcept;, floating-point-type operator-=(floating-point-type) noexcept;, memory_order::seq_cst.

## Control Flow
- `test<T>` calls `test_impl<T>` for non-volatile atomics and conditionally repeats with `std::add_volatile_t` when `std::atomic<T>::is_always_lock_free` is true.
- `main` instantiates the test for `float` and `double`; `long double` is often omitted or compile-only depending on known support constraints.
- Sequentially-consistent behavior is checked through the local floating-point `test_seq_cst` helper.
- Some operation paths spawn multiple threads to stress relaxed arithmetic or wait/notify behavior.

## Dependencies
- Standard headers used here: atomic, cassert, concepts, type_traits, utility, vector, thread.
- Test support dependencies: test_helper.h, test_macros.h, make_test_thread.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.types.generic/atomics.types.float`.
- Uses the local floating-point `test_helper.h` for memory-order helper checks when included.
- Complements generic atomic tests by covering the C++20 floating-point specialization-specific arithmetic and wait/notify APIs.

## Risks
- Floating-point atomic support is C++20-and-later and target-sensitive, especially for lock-free and volatile overload participation.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17; XFAIL: !has-64-bit-atomics.
- Threaded checks are either guarded by TEST_HAS_NO_THREADS or disabled through lit metadata where required.
