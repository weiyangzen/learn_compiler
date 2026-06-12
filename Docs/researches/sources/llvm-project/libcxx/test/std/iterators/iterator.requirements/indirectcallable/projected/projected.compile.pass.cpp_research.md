# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/indirectcallable/projected/projected.compile.pass.cpp

## Purpose
- This compile-only conformance test validates `std::projected` associated types and constraint rejection cases.
- Source-visible standard contract and comments: `#include <iterator>`; `#include <concepts>`; `using IntPtr = std::projected<int const*, std::identity>;`; `struct S { };`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::projected`, `std::identity`, `std::same_as`, `std::declval`, `std::iter_difference_t`, `std::ptrdiff_t`, `iter_difference_t`, `indirectly_readable`, `indirectly_regular_unary_invocable`, `weakly_incrementable`, `incrementable`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`.
- Local declarations/archetypes: alias `IntPtr`, struct `S`, alias `Cpp17InputIterator`, alias `Cpp20InputIterator`, alias `ForwardIterator`, alias `BidirectionalIterator`, alias `RandomAccessIterator`, alias `ContiguousIterator`, template declaration.
- Assertion/constraint surface: 24 `static_assert` occurrences, 0 runtime `assert` calls, 1 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`, `<concepts>`, `<cstddef>`, `<functional>`.
- Local test support headers: `"test_iterators.h"`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Shares iterator archetypes from `test_iterators.h`, so failures may indicate either `<iterator>` behavior or archetype compatibility.

## Risks
- The main signal is compile-time constraint satisfaction, so behavior regressions can escape if signatures still instantiate.
- Concept definitions are sensitive to common-reference, callable, and proxy-reference corner cases.

## Test/Build Signals
- File suffix classifies it as `compile-only conformance test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Compile success requires all 24 `static_assert` checks to evaluate as written.
