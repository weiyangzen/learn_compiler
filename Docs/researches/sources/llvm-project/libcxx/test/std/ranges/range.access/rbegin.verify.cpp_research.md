# Research: sources/llvm-project/libcxx/test/std/ranges/range.access/rbegin.verify.cpp

## Purpose
Negative compile-time coverage for `std::ranges::rbegin` ensuring the customization point object rejects an explicit template-argument call form.

## Important APIs/Data Structures
`std::ranges::rbegin` as a CPO object; invalid expression `std::ranges::rbegin<int(&)[10]>(a)`; diagnostic annotations using `expected-error`.

Local scaffolding observed in this file includes: static_assert checks, test. Header dependencies include <ranges>.

## Control Flow
Defines an array, attempts to call the CPO with explicit template arguments, and relies on the verify test harness to match the compile diagnostic. This is a header-style or compile-only file with no runtime `main` body.

## Dependencies
Depends on libc++ test support headers such as `test_macros.h` and `test_iterators.h` where needed, plus standard `<ranges>`, type traits, assertions, and utility headers. It intentionally models only the public CPO behavior visible from this test file.

## Integration Points
Integrated with the libc++ ranges access CPO test suite. It validates the public CPO contract consumed by range adaptors and algorithms that obtain reverse begin iterators generically.

## Risks
The test is diagnostic-text sensitive and intentionally small; if CPO call syntax diagnostics change, the expected-error pattern may need adjustment even when behavior is correct.

## Test/Build Signals
Lit verify test; UNSUPPORTED: c++03, c++11, c++14, c++17 It should fail compilation only at the annotated line.
