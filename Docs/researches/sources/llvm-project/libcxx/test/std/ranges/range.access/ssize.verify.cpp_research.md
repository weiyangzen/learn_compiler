# Research: sources/llvm-project/libcxx/test/std/ranges/range.access/ssize.verify.cpp

## Purpose
Negative compile-time coverage for `std::ranges::ssize` explicit template-argument misuse.

## Important APIs/Data Structures
`std::ranges::ssize` CPO object; invalid template-argument call syntax; clang verify `expected-error` annotations.

Local scaffolding observed in this file includes: test. Header dependencies include <ranges>.

## Control Flow
Creates a simple array and performs the intentionally ill-formed CPO call, with the harness checking that the compiler rejects it. This is a header-style or compile-only file with no runtime `main` body.

## Dependencies
Depends on libc++ test support headers such as `test_macros.h` and `test_iterators.h` where needed, plus standard `<ranges>`, type traits, assertions, and utility headers. It intentionally models only the public CPO behavior visible from this test file.

## Integration Points
Feeds the standard ranges access layer used by containers, views, and algorithms that query range cardinality generically.

## Risks
Diagnostic wording and CPO object call syntax are the only moving parts; behavioral coverage lives in the matching `.pass.cpp` file.

## Test/Build Signals
Lit verify test; UNSUPPORTED: c++03, c++11, c++14, c++17 It is expected to compile-fail at the annotated CPO call.
