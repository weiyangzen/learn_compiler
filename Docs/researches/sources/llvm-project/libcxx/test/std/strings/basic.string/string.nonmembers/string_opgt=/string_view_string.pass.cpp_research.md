# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string_opgt=/string_view_string.pass.cpp

## Purpose
This libc++ conformance test validates the nonmember `std::basic_string` greater-than ordering overload for a `std::basic_string_view` on the left and a `std::basic_string` on the right. It checks that `>` follows the same lexicographic content rules as `basic_string::compare`, with true when the left operand is lexicographically after the right operand and false for equality. The string-view cases also instantiate the test through `std::basic_string_view<char>` rather than through the pre-C++20 pointer overload comments.

## Important APIs/Data Structures
The central API is `operator>(basic_string_view, const basic_string&)` reached through implicit string-to-view support, annotated by the test comments as `constexpr` since C++20. The helper `test` template receives the two operands and the expected boolean, then asserts that the expression result matches. `test_string` supplies a fixed matrix of empty, short, medium, and longer literals, exercising equality, prefix/length differences, and increasing lexicographic values.

## Control Flow
`main` calls a constexpr-capable `test()` wrapper. That wrapper invokes `test_string` for the standard string type and, when the language mode supports it, for a `basic_string` using `min_allocator`. Each `test_string` call runs sixteen operand combinations covering identical pairs, empty-vs-nonempty pairs, and progressively larger lexical values. In C++20-and-later modes the entire wrapper is also checked by `static_assert`, so the operator must work during constant evaluation.

## Dependencies
The file depends only on `<string>` and `<cassert>` from the standard library plus libc++ test support headers `test_macros.h` and `min_allocator.h`. The string-view variants also rely on `std::string_view` being available through the included string support in the tested dialect. The tests intentionally avoid locale, streams, and project-wide helpers outside this small support set.

## Integration Points
This report belongs to the `basic.string` nonmember operator suite. It complements the sibling reports for the opposite operand order and the other comparison operators, collectively ensuring libc++ exposes a complete, symmetric comparison surface for strings, C strings, and string views. The `min_allocator` instantiation ties the overload to allocator-independent behavior rather than a `std::allocator` special case.

## Risks
The main risk is overload resolution drift: an implementation change could accidentally select pointer comparison, omit the string-view bridge, or make one operand direction behave differently from its sibling. Another risk is constexpr regression after C++20, because runtime assertions alone would miss failure in constant evaluation. The matrix is ASCII-only and does not cover custom traits, embedded NULs, or non-`char` string-view comparison in most of these legacy operator files.

## Test/Build Signals
A passing run compiles the overload in the active dialect, executes all assertions, and, in C++20-and-later modes, satisfies `static_assert(test())`. `TEST_STD_VER` gates allocator and constexpr coverage. There are no expected runtime outputs; assertion failure, compile failure, or a failed constant-evaluation assertion indicates a build/test signal.
