# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.stride.view/iterator/minus.pass.cpp

## Purpose

This file covers adaptor iterator random access subtraction and distance operations for the libc++ stride ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::stride_view` and `std::views::stride`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20` `friend constexpr difference_type operator-(const iterator& x, const iterator& y)` `friend constexpr difference_type operator-(default_sentinel_t, const iterator& x)` `friend constexpr difference_type operator-(const iterator& x, default_sentinel_t)`.

The iterator scenarios cover how the stride iterator records current position and stride remainder while preserving the base iterator category only when the base supports it.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::stride_view` and `std::views::stride`; this file specifically exercises `operator-`.
- Referenced standard ranges APIs include `std::ranges::distance`, `std::ranges::iterator_t`, `std::ranges::stride_view`.
- Local fixtures or aliases visible in this listed source include `ForwardView`, `InputView`, `BasicTestView`, `InputView`, `ForwardView`, `BidirView`, `RAView`, `SizedInputIter`.
- Notable declarations in the file: `template <class T>`; `using InputView = BasicTestView<cpp17_input_iterator<int*>, sized_sentinel<cpp17_input_iterator<int*>>>;`; `using StrideViewOverInputViewIter = std::ranges::iterator_t<std::ranges::stride_view<InputView>>;`; `using ForwardView                   = BasicTestView<forward_iterator<int*>, sized_sentinel<forward_iterator<int*>>>;`; `using StrideViewOverForwardViewIter = std::ranges::iterator_t<std::ranges::stride_view<ForwardView>>;`; `using BidirView = BasicTestView<bidirectional_iterator<int*>, sized_sentinel<bidirectional_iterator<int*>>>;`; `using StrideViewOverBidirViewIter = std::ranges::iterator_t<std::ranges::stride_view<BidirView>>;`; `using RAView                   = BasicTestView<random_access_iterator<int*>>;`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. Random access operations are checked against concrete offsets so stride arithmetic and sentinel remainders are visible.

## Dependencies

- Standard/library headers: `cassert`, `ranges`, `type_traits`, `vector`.
- Local libc++ test support headers: `../types.h`, `test_iterators.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ C++23 ranges adaptor tests for stride view. It exercises `<ranges>` against the shared iterator test matrix, checking that iterator category, distance, sentinel, and CPO behavior line up with the standard wording. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Stride view depends on precise distance and remainder accounting. Regressions can show up in end iterator construction, random access arithmetic, propagation of iterator concepts, `iter_move`/`iter_swap` forwarding, and stride values that do not evenly divide the base range. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this stride test is intended for C++23 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`.
- Assertion mix: 13 compile-time assertion(s), 26 runtime assertion(s), and 0 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
