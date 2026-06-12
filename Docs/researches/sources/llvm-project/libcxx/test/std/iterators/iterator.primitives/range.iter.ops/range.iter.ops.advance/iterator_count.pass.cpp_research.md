# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/range.iter.ops/range.iter.ops.advance/iterator_count.pass.cpp

## Purpose
- This runtime/compile conformance test covers the `std::ranges::advance` overload exercised by `iterator + count`.
- Source-visible standard contract and comments: `ranges::advance(it, n)`; `#include <iterator>`; `template <bool Count, typename It>`; `using Difference = std::iter_difference_t<It>;`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::iter_difference_t`, `std::ranges::advance`, `std::random_access_iterator`, `std::max`, `std::min`, `std::size_t`, `ranges::advance`, `iter_difference_t`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, `contiguous_iterator`, `output_iterator`, `input_iterator`.
- Local declarations/archetypes: template declaration, function `check`, alias `Difference`, function `test`, function `main`.
- Assertion/constraint surface: 1 `static_assert` occurrences, 5 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- A `constexpr` test routine exercises the API so the same path can be checked during constant evaluation.
- `main` invokes the test helpers and returns success when all assertions and compile-time checks pass.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`, `<algorithm>`, `<cassert>`.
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
- Compile success requires all 1 `static_assert` checks to evaluate as written.
- Runtime success requires all 5 `assert` checks to hold when executed.
