# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.ref/requires-trivially-copyable.verify.cpp

## Purpose
This libc++ `atomic_ref` test checks that `std::atomic_ref<T>` rejects non-trivially-copyable `T` with the expected diagnostic.

## Important APIs/Data Structures
- Primary API: `atomic_ref<T>` trivially-copyable requirement.
- Backing storage is a real `T` object, usually aligned with `std::atomic_ref<T>::required_alignment`, then observed or modified through `std::atomic_ref<T>`.
- Type coverage comes from operation-specific templates and, where included, `atomic_helpers.h` type-list helpers.
- Commented synopsis entries in the source include: <atomic_ref>, class atomic_ref;, expected-error-re@*:* {{static assertion failed {{.*}}atomic_ref<T> requires that 'T' be a trivially copyable type}}.

## Control Flow
- The source intentionally instantiates an invalid `atomic_ref` and relies on expected-error annotations.

## Dependencies
- Standard headers used here: atomic.
- Test support dependencies: none beyond the standard library and libc++ test support headers visible in the file.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.ref`, which covers the C++20 `std::atomic_ref` facility.
- Aligns backing objects with `std::atomic_ref<T>::required_alignment` before binding references.

## Risks
- Many cases are target-sensitive because large or 64-bit atomics may not be lock-free or may be unavailable on some configurations.
- Compile-only diagnostics prove type-system constraints but do not execute runtime atomic operations.

## Test/Build Signals
- Verify test: success requires the annotated expected diagnostics to match the compiler output.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17.
