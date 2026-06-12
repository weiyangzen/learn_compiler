# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/range.iter.ops/range.iter.ops.distance/iterator_sentinel.pass.cpp

## Purpose
- This runtime/compile conformance test covers the `std::ranges::distance` overload or defect-regression scenario represented by `iterator_sentinel`.
- Source-visible standard contract and comments: `template<class I, sentinel_for<I> S>`; `constexpr iter_difference_t<I> ranges::distance(I first, S last);`; `template<class I, sized_sentinel_for<decay_t<I>> S>`; `constexpr iter_difference_t<I> ranges::distance(I&& first, S last); // TODO: update when LWG3664 is resolved`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::sentinel_for`, `std::sized_sentinel_for`, `std::ranges::distance`, `std::iter_difference_t`, `std::forward_iterator`, `std::same_as`, `std::deque`, `std::views::join`, `std::size_t`, `std::is_copy_constructible_v`, `std::is_invocable_v`, `std::vector`, `std::array`, `ranges::distance`.
- Local declarations/archetypes: template declaration, function `test_unsized`, function `test_sized`, struct `StrideCounter`, alias `value_type`, alias `difference_type`, struct `SizedStrideCounter`, function `test_stride_counting`, alias `Container`, function `test`, alias `It`, alias `Sent`.
- Assertion/constraint surface: 25 `static_assert` occurrences, 26 runtime `assert` calls, 1 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- A `constexpr` test routine exercises the API so the same path can be checked during constant evaluation.
- `main` invokes the test helpers and returns success when all assertions and compile-time checks pass.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<array>`, `<cassert>`, `<deque>`, `<iterator>`, `<ranges>`, `<vector>`.
- Local test support headers: `"test_iterators.h"`, `"test_macros.h"`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Shares iterator archetypes from `test_iterators.h`, so failures may indicate either `<iterator>` behavior or archetype compatibility.
- Uses `test_macros.h` for dialect gates, libc++ extension checks, or constexpr/static assertion portability.
- Exercises C++20 ranges customization points that algorithms and range adaptors depend on for iterator movement and measurement.

## Risks
- Runtime assertions cover selected archetypes; untested iterator categories or cv/ref combinations may still regress.
- Sized-sentinel fast paths and bidirectional negative counts can diverge from the linear iterator paths.

## Test/Build Signals
- File suffix classifies it as `runtime/compile conformance test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Compile success requires all 25 `static_assert` checks to evaluate as written.
- Runtime success requires all 26 `assert` checks to hold when executed.
