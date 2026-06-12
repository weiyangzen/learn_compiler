# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.ref/bitwise_xor_assign.pass.cpp

## Purpose
This libc++ `atomic_ref` test checks integral-only `operator^=` on `std::atomic_ref<T>` and rejects non-integral specializations.

## Important APIs/Data Structures
- Primary API: `atomic_ref::operator^=(integral-type)`.
- Backing storage is a real `T` object, usually aligned with `std::atomic_ref<T>::required_alignment`, then observed or modified through `std::atomic_ref<T>`.
- Type coverage comes from operation-specific templates and, where included, `atomic_helpers.h` type-list helpers.
- Commented synopsis entries in the source include: integral-type operator|=(integral-type) const noexcept;.

## Control Flow
- Template functors are instantiated over libc++ helper-provided type lists such as integral, floating, pointer, and user-defined atomic-sized types.
- `main` dispatches the operation-specific test templates and returns `0` after all assertions pass.

## Dependencies
- Standard headers used here: atomic, cassert, concepts, type_traits, utility.
- Test support dependencies: atomic_helpers.h, test_macros.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.ref`, which covers the C++20 `std::atomic_ref` facility.
- Uses `atomic_helpers.h` type iteration so the same API contract is checked across multiple categories and sizes.
- Aligns backing objects with `std::atomic_ref<T>::required_alignment` before binding references.

## Risks
- Many cases are target-sensitive because large or 64-bit atomics may not be lock-free or may be unavailable on some configurations.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17; XFAIL: !has-64-bit-atomics.
