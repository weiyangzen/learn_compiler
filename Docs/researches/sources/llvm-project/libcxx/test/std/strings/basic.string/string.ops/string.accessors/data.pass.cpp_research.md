# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string.accessors/data.pass.cpp

## Purpose
This libc++ test validates both const and non-const `basic_string::data()`. It checks contiguous storage and null termination for const access in all modes and mutable pointer access in C++17-and-later modes.

## Important APIs/Data Structures
The tested APIs are `const charT* data() const` and, when `TEST_STD_VER > 14`, `charT* data()`. Both helpers use `traits_type::compare` against `&s[0]` and `traits_type::eq` to verify the trailing value-initialized character.

## Control Flow
`test_string` first calls `test_const` on empty, short, medium, and longer strings. In C++17-and-later branches it constructs mutable strings of the same lengths and calls `test_nonconst`. `test()` runs the matrix for `std::string` and C++11 `min_allocator`; `main` adds C++20 constant-evaluation coverage.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. Standard-version feature macros control mutable data and constexpr checks.

## Integration Points
This file complements `c_str.pass.cpp` by validating the more general data accessor used by string-view construction, low-level I/O, and user code that needs contiguous storage. The non-const branch is important for C++17's mutable buffer API.

## Risks
The risks are incorrect null termination, a returned pointer that is not aligned with element zero, or non-const `data()` being absent/mis-typed in C++17+. The test does not write through the mutable pointer, so it verifies exposure rather than mutation effects.

## Test/Build Signals
Passing signals are successful runtime assertions and successful `static_assert(test())` in C++20-and-later modes. Compile failure in the C++17 branch would signal missing mutable `data()`.
