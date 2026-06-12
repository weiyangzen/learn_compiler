# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/sentinel/equal.pass.cpp

## Purpose

This file covers adaptor sentinel equality comparison semantics and constraints for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `friend constexpr bool operator==(const iterator& x, const sentinel& y);`.

The sentinel tests validate end comparison and parent-view construction for non-common split iteration.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises `operator==`.
- Referenced standard ranges APIs include `std::ranges::common_range`, `std::ranges::single_view`, `std::ranges::split_view`, `std::ranges::subrange`.
- Notable declarations in the file: `template <class Iter>`; `constexpr void testOne() {`; `using Sent      = sentinel_wrapper<Iter>;`; `using Range     = std::ranges::subrange<Iter, Sent>;`; `using SplitView = std::ranges::split_view<Range, std::ranges::single_view<int>>;`; `constexpr bool test() {`; `int main(int, char**) {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior.

## Dependencies

- Standard/library headers: `algorithm`, `cassert`, `concepts`, `ranges`.
- Local libc++ test support headers: `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 2 compile-time assertion(s), 8 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
