# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.special/swap.pass.cpp

## Purpose
This libc++ test validates the nonmember `swap(basic_string&, basic_string&)` overload. It ensures unqualified `swap` exchanges string contents correctly and maintains libc++ invariants and ASan annotations across multiple sizes and allocator types.

## Important APIs/Data Structures
The important API is nonmember `swap(lhs, rhs)` for `std::basic_string`, constexpr since C++20. The test instantiates `std::string` and C++11 allocator variants using `min_allocator` and `safe_allocator`, and checks `__invariants()` plus `is_string_asan_correct` after every swap.

## Control Flow
The helper copies both operands, calls unqualified `swap(s1, s2)`, and asserts that the operands now equal the opposite snapshots. `test_string` enumerates empty, short, medium, long, and explicitly long heap-backed strings in many pairings. `test()` invokes the matrix for active allocator variants, and `main` adds C++20 constant-evaluation coverage through `static_assert`.

## Dependencies
The file includes `<string>`, `<stdexcept>`, `<algorithm>`, and `<cassert>`, plus libc++ `test_macros.h`, `min_allocator.h`, and `asan_testing.h`. It depends on libc++ debug-only invariant helpers through `LIBCPP_ASSERT`.

## Integration Points
This file is the nonmember counterpart of the member `basic_string::swap` modifier test. It verifies the ADL-visible standard customization point used by generic algorithms and user code.

## Risks
A library could implement member swap correctly but fail the nonmember forwarding overload, miss constexpr annotation, or lose ASan annotation correctness in an unqualified swap path. Coverage is content- and annotation-focused; it does not inspect allocator propagation directly.

## Test/Build Signals
A pass requires all runtime assertions and `LIBCPP_ASSERT`s to succeed. C++20-and-later configurations also require `static_assert(test())` to compile.
