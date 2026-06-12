# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/range.lazy.split.outer/increment.pass.cpp

## Purpose

This file covers lazy split outer iterator preincrement and postincrement behavior across delimiters or stride boundaries for the libc++ lazy split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::lazy_split_view` and `std::views::lazy_split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `constexpr outer-iterator& outer-iterator::operator++();` `constexpr decltype(auto) outer-iterator::operator++(int);`.

The focus is the outer iterator that advances from one split component to the next.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::lazy_split_view` and `std::views::lazy_split`; this file specifically exercises `operator++`.
- Referenced standard ranges APIs include `std::ranges::equal`, `std::views::lazy_split`.
- Local fixtures or aliases visible in this listed source include `SplitViewForward`, `SplitViewInput`.
- Notable declarations in the file: `constexpr bool test() {`; `using namespace std::string_literals;`; `using namespace std::string_view_literals;`; `int main(int, char**) {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. The test also exercises adaptor-object call syntax or pipe syntax, so failures can come from closure object plumbing as well as the view type itself. Random access operations are checked against concrete offsets so stride arithmetic and sentinel remainders are visible.

## Dependencies

- Standard/library headers: `ranges`, `algorithm`, `cassert`, `string`.
- Local libc++ test support headers: `../types.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges conformance coverage for lazy split. Its results exercise the implementation in `<ranges>` plus libc++ test iterator helpers and, for nested iterator tests, the exposition-only outer/inner/value machinery exposed through public behavior. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Lazy split is sensitive to iterator invalidation, one-pass input ranges, empty pattern semantics, and the boundary between the outer iterator and inner value view. Regressions often appear only when delimiters are ranges rather than scalar values, when const and non-const iterator types differ, or when post-increment crosses a delimiter. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this lazy split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 9 compile-time assertion(s), 21 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
