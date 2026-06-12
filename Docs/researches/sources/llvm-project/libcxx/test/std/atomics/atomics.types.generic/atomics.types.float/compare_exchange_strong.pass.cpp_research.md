# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/atomics.types.float/compare_exchange_strong.pass.cpp

## Purpose
This libc++ floating-point atomics test checks strong compare-exchange overloads for floating-point atomics, including expected-value updates and ordering forms.

## Important APIs/Data Structures
- Primary API: `atomic<T>::compare_exchange_strong`.
- The concrete specializations are `std::atomic<float>` and `std::atomic<double>` in runtime tests, with `long double` covered only where the source explicitly instantiates it.
- Concepts or static assertions check noexcept-ness, return types, and volatile overload participation relative to `is_always_lock_free`.
- Commented synopsis entries in the source include: bool compare_exchange_strong(T& expected, T desired,, memory_order success, memory_order failure) volatile noexcept;, memory_order success, memory_order failure) noexcept;, memory_order order = memory_order::seq_cst) volatile noexcept;, memory_order order = memory_order::seq_cst) noexcept;, static_assert(HasVolatileCompareExchangeStrong<T, MemoryOrder...> == std::atomic<T>::is_always_lock_free);.

## Control Flow
- `test<T>` calls `test_impl<T>` for non-volatile atomics and conditionally repeats with `std::add_volatile_t` when `std::atomic<T>::is_always_lock_free` is true.
- `main` instantiates the test for `float` and `double`; `long double` is often omitted or compile-only depending on known support constraints.
- Sequentially-consistent behavior is checked through the local floating-point `test_seq_cst` helper.
- Release/acquire behavior is checked through the local floating-point `test_acquire_release` helper.

## Dependencies
- Standard headers used here: atomic, cassert, concepts, type_traits.
- Test support dependencies: test_helper.h, test_macros.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.types.generic/atomics.types.float`.
- Uses the local floating-point `test_helper.h` for memory-order helper checks when included.
- Complements generic atomic tests by covering the C++20 floating-point specialization-specific arithmetic and wait/notify APIs.

## Risks
- Floating-point atomic support is C++20-and-later and target-sensitive, especially for lock-free and volatile overload participation.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17; XFAIL: !has-64-bit-atomics.
