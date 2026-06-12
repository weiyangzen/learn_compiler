# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/sentinel/ctor.parent.pass.cpp

## Purpose

This file covers adaptor sentinel sentinel or iterator construction from the parent view for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `constexpr explicit sentinel(split_view& parent);`.

The sentinel tests validate end comparison and parent-view construction for non-common split iteration.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::sentinel_t`, `std::ranges::single_view`, `std::ranges::split_view`, `std::ranges::subrange`.
- Notable declarations in the file: `using Range     = std::ranges::subrange<int*, sentinel_wrapper<int*>>;`; `using SplitView = std::ranges::split_view<Range, std::ranges::single_view<int>>;`; `using SplitSent = std::ranges::sentinel_t<SplitView>;`; `constexpr bool test() {`; `int main(int, char**) {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior.

## Dependencies

- Standard/library headers: `cassert`, `ranges`, `type_traits`.
- Local libc++ test support headers: `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 3 compile-time assertion(s), 2 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
