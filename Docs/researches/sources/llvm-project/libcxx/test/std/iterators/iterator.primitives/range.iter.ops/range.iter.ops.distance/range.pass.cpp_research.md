# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/range.iter.ops/range.iter.ops.distance/range.pass.cpp

## Purpose
- This runtime/compile conformance test covers the `std::ranges::distance` overload or defect-regression scenario represented by `range`.
- Source-visible standard contract and comments: `template<range R>`; `constexpr range_difference_t<R> ranges::distance(R&& r);`; `#include <iterator>`; `template<class It, class Sent>`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::ranges::distance`, `std::ranges::range_difference_t`, `std::ptrdiff_t`, `std::ranges::subrange`, `std::ranges::subrange_kind::unsized`, `std::is_invocable_v`, `std::ranges::subrange_kind::sized`, `ranges::distance`, `ranges::range_difference_t`, `ranges::subrange`, `ranges::subrange_kind::unsized`, `ranges::subrange_kind::sized`, `forward_iterator`, `bidirectional_iterator`.
- Local declarations/archetypes: template declaration, function `test_ordinary`, struct `R`, function `test`, alias `R`, alias `It`, alias `Sent`, function `main`.
- Assertion/constraint surface: 7 `static_assert` occurrences, 12 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- A `constexpr` test routine exercises the API so the same path can be checked during constant evaluation.
- `main` invokes the test helpers and returns success when all assertions and compile-time checks pass.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`, `<cassert>`, `<ranges>`.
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
- Compile success requires all 7 `static_assert` checks to evaluate as written.
- Runtime success requires all 12 `assert` checks to hold when executed.
