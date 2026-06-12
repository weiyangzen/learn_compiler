# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/adaptor.pass.cpp

## Purpose

This file covers the range adaptor object, direct calls, partial application, and pipe composition for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

Type identity is part of the contract; a passing runtime result alone would not satisfy the test.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::split_view`, `std::ranges::transform_view`, `std::ranges::view_base`, `std::ranges::views::split`, `std::views::split`, `std::views::transform`.
- Notable declarations in the file: `struct SomeView : std::ranges::view_base {`; `struct NotAView { };`; `constexpr bool test() {`; `using Result = std::ranges::split_view<SomeView, std::string_view>;`; `using Result = std::ranges::split_view<std::ranges::transform_view<SomeView, decltype(f)>, std::string_view>;`; `using Result = std::ranges::transform_view<std::ranges::split_view<SomeView, std::string_view>, decltype(f)>;`; `struct X { };`; `int main(int, char**) {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself.

## Dependencies

- Standard/library headers: `ranges`, `array`, `cassert`, `concepts`, `string_view`, `utility`.
- Local libc++ test support headers: `test_iterators.h`, `test_range.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 14 compile-time assertion(s), 10 runtime assertion(s), and 6 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
