# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/general.pass.cpp

## Purpose

This file checks split view output over strings and ranges, including empty fields, delimiter placement at boundaries, and repeated delimiters. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `These test check the output `split_view` produces for a variety of inputs, including many corner cases, with no` `Make sure that a string literal and a `string_view` produce the same results (which isn't always the case, see` `These tests show characteristic examples of how using string literals with `split_view` produces unexpected`.

The scenarios cover empty inputs, delimiters at boundaries, adjacent delimiters, and multi-element patterns.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::equal`, `std::ranges::range`, `std::ranges::split_view`, `std::ranges::view`, `std::ranges::views::split`, `std::views::split`.
- Notable declarations in the file: `template <std::ranges::view View, std::ranges::range Expected>`; `constexpr bool is_equal(View& view, const Expected& expected) {`; `template <class T, class Separator, class U, std::size_t M>`; `constexpr bool test_function_call(T&& input, Separator&& separator, std::array<U, M> expected) {`; `constexpr bool test_with_piping(T&& input, Separator&& separator, std::array<U, M> expected) {`; `constexpr bool test_l_r_values() {`; `using namespace std::string_view_literals;`; `constexpr bool test_string_literal_separator() {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `algorithm`, `array`, `cassert`, `concepts`, `map`, `ranges`, `string`, `string_view`, `utility`, `vector`.
- Local libc++ test support headers: `test_macros.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 4 compile-time assertion(s), 26 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
