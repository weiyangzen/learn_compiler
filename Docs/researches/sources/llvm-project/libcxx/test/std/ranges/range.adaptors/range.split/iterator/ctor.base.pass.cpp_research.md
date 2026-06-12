# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.split/iterator/ctor.base.pass.cpp

## Purpose

This file covers adaptor iterator iterator construction from an underlying base iterator position for the libc++ split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::split_view` and `std::views::split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `constexpr iterator(split_view& parent, iterator_t<V> current, subrange<iterator_t<V>> next);`.

The iterator tests validate traversal over split subranges and the iterator state that tracks the beginning of the next search window.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::split_view` and `std::views::split`; this file specifically exercises the named constructor, adaptor, or conformance surface.
- Referenced standard ranges APIs include `std::ranges::iterator_t`, `std::ranges::split_view`, `std::ranges::subrange`, `std::ranges::view_base`.
- Local fixtures or aliases visible in this listed source include `ForwardIterBase`.
- Notable declarations in the file: `struct TracedMoveIter : ForwardIterBase<TracedMoveIter> {`; `struct TracedMoveView : std::ranges::view_base {`; `constexpr bool test() {`; `using SplitView = std::ranges::split_view<TracedMoveView, TracedMoveView>;`; `using SplitIter = std::ranges::iterator_t<SplitView>;`; `int main(int, char**) {`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior.

## Dependencies

- Standard/library headers: `cassert`, `ranges`.
- Local libc++ test support headers: `../types.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges adaptor tests for split view. It validates `<ranges>` behavior through public constructors, adaptor objects, iterators, sentinels, and helper ranges from the libc++ test support layer. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Split view is sensitive to delimiter search state, empty-field production, common versus non-common sentinels, and iterator equality at the end of the final subrange. Constructor constraints and `views::all` wrapping are common regression points. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 1 compile-time assertion(s), 3 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
