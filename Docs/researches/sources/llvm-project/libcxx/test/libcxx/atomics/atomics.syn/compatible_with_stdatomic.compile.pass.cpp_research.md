# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.syn/compatible_with_stdatomic.compile.pass.cpp

## Purpose
Verifies the C++23 behavior where libc++ `<stdatomic.h>` redirects compatibly to `<atomic>` and can be included before it.

## Important APIs/Data Structures
Uses `atomic_int`, `std::atomic<int>`, and `std::is_same`.

## Control Flow
The file includes `<stdatomic.h>` first, then `<atomic>`, then asserts `atomic_int` is the same type as `std::atomic<int>`.

## Dependencies
Requires threads and C++23 or later; excludes C++03 through C++20.

## Integration Points
Covers the C++23 header integration point between C compatibility spelling and C++ atomic templates.

## Risks
If pre-C++23 macro interactions leak into C++23, including `<stdatomic.h>` first may break `<atomic>`. The test is compile-only and checks a single typedef.

## Test/Build Signals
Compile-time `static_assert` is the signal; successful inclusion order is part of the coverage.
