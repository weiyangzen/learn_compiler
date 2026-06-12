# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.ref/compare_exchange_weak.pass.cpp

## Purpose
This libc++ `atomic_ref` test checks weak compare-exchange overloads for `std::atomic_ref<T>`, including retry-sensitive expected-value updates and memory-order forms.

## Important APIs/Data Structures
- Primary API: `atomic_ref::compare_exchange_weak`.
- Backing storage is a real `T` object, usually aligned with `std::atomic_ref<T>::required_alignment`, then observed or modified through `std::atomic_ref<T>`.
- Type coverage comes from operation-specific templates and, where included, `atomic_helpers.h` type-list helpers.
- Commented synopsis entries in the source include: bool compare_exchange_weak(T&, T, memory_order, memory_order) const noexcept;, bool compare_exchange_weak(T&, T, memory_order = memory_order::seq_cst) const noexcept;.

## Control Flow
- Template functors are instantiated over libc++ helper-provided type lists such as integral, floating, pointer, and user-defined atomic-sized types.
- Sequentially-consistent ordering is checked through `test_seq_cst` helper lambdas.
- Release/acquire behavior is checked through `test_acquire_release` helper lambdas.
- `main` dispatches the operation-specific test templates and returns `0` after all assertions pass.

## Dependencies
- Standard headers used here: atomic, concepts, cassert, type_traits.
- Test support dependencies: atomic_helpers.h, test_helper.h, test_macros.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.ref`, which covers the C++20 `std::atomic_ref` facility.
- Uses `atomic_helpers.h` type iteration so the same API contract is checked across multiple categories and sizes.
- Uses the local `test_helper.h` memory-order helpers for cross-thread ordering checks.
- Aligns backing objects with `std::atomic_ref<T>::required_alignment` before binding references.

## Risks
- Many cases are target-sensitive because large or 64-bit atomics may not be lock-free or may be unavailable on some configurations.
- Weak compare-exchange can fail spuriously, so the test must distinguish allowed retry behavior from incorrect expected-value handling.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17; XFAIL: !has-64-bit-atomics; XFAIL: !has-1024-bit-atomics; ADDITIONAL_COMPILE_FLAGS(cl-style-warnings): /wd4310.
