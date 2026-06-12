# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/general.pass.cpp

## Purpose

This file checks the observable tokenization produced by lazy split over strings, tiny delimiter ranges, string literals, empty delimiters, lvalue/rvalue views, and non-character map values. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::lazy_split_view` and `std::views::lazy_split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `template <class View, class Pattern>` `class std::ranges::lazy_split_view;` `These test check the output `lazy_split_view` produces for a variety of inputs, including many corner cases, with no`.

The scenarios include character and range delimiters, string literals with null terminators, empty patterns, `views::lazy_split` pipe syntax, lvalue and rvalue inputs, and non-character map values. Type identity is part of the contract; a passing runtime result alone would not satisfy the test.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::lazy_split_view` and `std::views::lazy_split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::equal`, `std::ranges::lazy_split_view`, `std::ranges::range`, `std::ranges::range_value_t`, `std::ranges::split_view`, `std::ranges::view`, `std::ranges::views::lazy_split`, `std::views::lazy_split`.
- Local fixtures or aliases visible in this listed source include `CopyableView`, `ForwardView`, `InputView`, `ForwardTinyView`, `CopyableView`, `InputView`, `ForwardView`.
- Notable declarations in the file: `template <class Char>`; `class BasicSmallString {`; `template <class I, class S>`; `template <std::ranges::range R>`; `template <std::ranges::view View, std::ranges::range Expected>`; `constexpr bool is_equal(View& view, const Expected& expected) {`; `using Char = std::ranges::range_value_t<std::ranges::range_value_t<View>>;`; `using Str = BasicSmallString<Char>;`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `ranges`, `algorithm`, `array`, `cassert`, `concepts`, `map`, `string_view`, `string`, `utility`, `vector`.
- Local libc++ test support headers: `types.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges conformance coverage for lazy split. Its results exercise the implementation in `<ranges>` plus libc++ test iterator helpers and, for nested iterator tests, the exposition-only outer/inner/value machinery exposed through public behavior. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Lazy split is sensitive to iterator invalidation, one-pass input ranges, empty pattern semantics, and the boundary between the outer iterator and inner value view. Regressions often appear only when delimiters are ranges rather than scalar values, when const and non-const iterator types differ, or when post-increment crosses a delimiter. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this lazy split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 4 compile-time assertion(s), 29 runtime assertion(s), and 5 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
