# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/atomics.types.float/copy.compile.pass.cpp

## Purpose
This libc++ floating-point atomics test checks copy-related type traits and deleted copy operations for floating-point atomic specializations.

## Important APIs/Data Structures
- Primary API: copy construction and copy assignment constraints for `std::atomic<T>`.
- The concrete specializations are `std::atomic<float>` and `std::atomic<double>` in runtime tests, with `long double` covered only where the source explicitly instantiates it.
- Concepts or static assertions check noexcept-ness, return types, and volatile overload participation relative to `is_always_lock_free`.
- Commented synopsis entries in the source include: atomic& operator=(const atomic&) = delete;, atomic& operator=(const atomic&) volatile = delete;.

## Control Flow
- `main` instantiates the test for `float` and `double`; `long double` is often omitted or compile-only depending on known support constraints.
- The file is compile-only and relies on type traits/static assertions rather than runtime assertions.

## Dependencies
- Standard headers used here: atomic, type_traits.
- Test support dependencies: none beyond the standard library and libc++ test support headers visible in the file.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.types.generic/atomics.types.float`.
- Uses the local floating-point `test_helper.h` for memory-order helper checks when included.
- Complements generic atomic tests by covering the C++20 floating-point specialization-specific arithmetic and wait/notify APIs.

## Risks
- Floating-point atomic support is C++20-and-later and target-sensitive, especially for lock-free and volatile overload participation.
- Compile-only checks validate declarations and traits, not runtime memory-order behavior.

## Test/Build Signals
- Compile-only conformance test: success is compilation of the declarations, expressions, and static assertions.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17.
