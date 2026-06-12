# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string_op+/allocator_propagation.pass.cpp

## Purpose
This C++20-and-later libc++ conformance test verifies allocator selection for every major `std::basic_string` concatenation overload, matching the P1165R1 rules. It focuses on whether concatenation chooses `select_on_container_copy_construction` for lvalue operands and preserves the allocator from moved operands for rvalue cases.

## Important APIs/Data Structures
The test defines `soccc_allocator<T>`, an allocator that records how many times `select_on_container_copy_construction()` is called and stores a per-result counter. It then forms `std::basic_string<CharT, char_traits<CharT>, soccc_allocator<CharT>>` values and exercises `operator+` for string/string, string/C-string, string/character, C-string/string, and character/string combinations with lvalue and rvalue operands.

## Control Flow
For each concatenation form, the test constructs two strings with distinct allocator counters, performs one `operator+`, and asserts both the address of the allocator counter carried by the result and the local SOC3 counter value. Lvalue string operands are expected to call `select_on_container_copy_construction`; rvalue operands are expected to transfer the moved string allocator without incrementing either counter. `main` runs the matrix for `char`, optionally `wchar_t`, and repeats the supported character cases in `static_assert`.

## Dependencies
The file uses `<string>` and `<cassert>`, plus `test_macros.h` for standard-version and wide-character gates. The custom allocator delegates actual storage to `std::allocator`, so the test isolates allocator propagation rather than memory-resource behavior. It is marked unsupported before C++20 because the tested propagation rule set is modern.

## Integration Points
This is the allocator-contract companion to the content-oriented `string_op+` tests. It protects libc++'s overload implementations from constructing the correct characters with the wrong allocator, which matters for ABI-visible allocator behavior and user-defined allocator semantics. It also feeds into constexpr string support because the allocator methods are `constexpr`.

## Risks
A string concatenation refactor may preserve textual results while silently regressing allocator provenance. Rvalue overloads are especially sensitive because choosing the wrong operand allocator changes whether SOCCC is called. The test does not validate final character contents, capacity growth strategy, or all Unicode character aliases, so it should be read as allocator-propagation coverage only.

## Test/Build Signals
The file has `UNSUPPORTED: c++03, c++11, c++14, c++17`; it should build and run only in C++20 or later libc++ test configurations. Passing signals are successful assertions for runtime `char`/`wchar_t` cases and successful `static_assert` constant evaluation where enabled. Any allocator-counter mismatch indicates a standards-conformance failure.
