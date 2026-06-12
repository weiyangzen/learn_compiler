# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/range.lazy.split.inner/iter_move.pass.cpp

## Purpose

This file covers lazy split inner iterator customization-point behavior for `iter_move` and its `noexcept` propagation for the libc++ lazy split ranges adaptor. It belongs to the scoped libc++ ranges adaptor test subset and should be read as a conformance test for `std::ranges::lazy_split_view` and `std::views::lazy_split`, not as production implementation code. Source synopsis/comments call out: `UNSUPPORTED: c++03, c++11, c++14, c++17` `friend constexpr decltype(auto) iter_move(const inner-iterator& i)`.

The focus is the nested inner iterator reached by dereferencing an outer iterator value, so the test indirectly checks how the parent lazy split view shares traversal state with the current subrange. The source explicitly checks exception specifications, so behavioral compatibility includes both value semantics and `noexcept` propagation. Type identity is part of the contract; a passing runtime result alone would not satisfy the test.

## Important APIs/Data Structures

- Primary standard surface: `std::ranges::lazy_split_view` and `std::views::lazy_split`; this file specifically exercises `iter_move`.
- Referenced standard ranges APIs include `std::ranges::iter_move`, `std::ranges::iterator_t`, `std::ranges::lazy_split_view`, `std::ranges::split_view`, `std::ranges::view_base`.
- Local fixtures or aliases visible in this listed source include `SplitViewForward`, `SplitViewInput`, `MaybeNoexceptIterator`.
- Notable declarations in the file: `template <bool IsNoexcept = false>`; `struct MaybeNoexceptIterator {`; `using value_type = int;`; `using difference_type = std::ptrdiff_t;`; `struct View : std::ranges::view_base {`; `constexpr bool test() {`; `using ThrowingSplitView = std::ranges::lazy_split_view<adl::View<false>, adl::View<false>>;`; `using ThrowingValueType = std::ranges::iterator_t<ThrowingSplitView>::value_type;`.

## Control Flow

A `constexpr` test function builds representative base ranges, constructs the adaptor under test, and checks behavior with compile-time-friendly assertions. `main` runs the same logic through `static_assert`, so the behavior must be valid during constant evaluation when the inputs permit it. Runtime `assert` calls verify observable iterator positions, dereferenced values, equality, sizes, or produced subranges. Additional `static_assert` checks validate concepts, overload availability, associated types, and `noexcept` or constraint behavior. Custom iterator/range helpers route CPO calls through ADL to confirm forwarding and exception specifications. Random access operations are checked against concrete offsets so stride arithmetic and sentinel remainders are visible.

## Dependencies

- Standard/library headers: `iterator`, `cassert`, `type_traits`, `utility`.
- Local libc++ test support headers: `../types.h`. Dependencies outside this work item are noted only as included helpers, not researched separately.

## Integration Points

The file integrates with libc++ ranges conformance coverage for lazy split. Its results exercise the implementation in `<ranges>` plus libc++ test iterator helpers and, for nested iterator tests, the exposition-only outer/inner/value machinery exposed through public behavior. The report path mirrors the source path so higher-level research indexes can map this exact test back to its source file.

## Risks

Lazy split is sensitive to iterator invalidation, one-pass input ranges, empty pattern semantics, and the boundary between the outer iterator and inner value view. Regressions often appear only when delimiters are ranges rather than scalar values, when const and non-const iterator types differ, or when post-increment crosses a delimiter. This file also makes exception-specification propagation observable. Const-qualified overload behavior is part of the regression surface. The test should not be simplified to only happy-path iteration because many failures are constraint, overload, or associated-type regressions rather than obvious wrong output.

## Test/Build Signals

- Standard mode signal: this lazy split test is intended for C++20 or later; explicit lit annotations are `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Assertion mix: 5 compile-time assertion(s), 6 runtime assertion(s), and 4 explicit same-type/concept identity check(s) were detected.
- The file is a `.pass.cpp` runtime/constexpr conformance test; `main` normally invokes the test function and also uses `static_assert` when constant evaluation is expected.
