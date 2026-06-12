# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/alg.req.permutable/permutable.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the C++20 algorithm requirement concept `permutable` and its constraints.
- Source-visible standard contract and comments: `template<class I>`; `concept permutable = see below; // Since C++20`; `#include <iterator>`; `using AllConstraintsSatisfied = forward_iterator<int*>;`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::forward_iterator`, `std::indirectly_movable_storable`, `std::indirectly_swappable`, `std::permutable`, `ranges::iter_swap`, `iter_swap`, `indirectly_movable_storable`, `indirectly_swappable`, `indirectly_readable`, `forward_iterator`, `input_iterator`, `permutable`.
- Local declarations/archetypes: alias `AllConstraintsSatisfied`, alias `NotAForwardIterator`, struct `NonCopyable`, alias `NotIMS`.
- Assertion/constraint surface: 12 `static_assert` occurrences, 0 runtime `assert` calls, 2 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`.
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
- Compile success requires all 12 `static_assert` checks to evaluate as written.
