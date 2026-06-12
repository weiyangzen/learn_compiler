# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/iterator.concepts/iterator.concept.bidir/bidirectional_iterator.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the C++20 iterator concept `bidirectional_iterator` and nearby negative cases.
- Source-visible standard contract and comments: `template<class T>`; `concept bidirectional_iterator;`; `#include <iterator>`; `#include <concepts>`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::bidirectional_iterator`, `std::ptrdiff_t`, `std::bidirectional_iterator_tag`, `std::input_iterator`, `std::forward_iterator`, `std::forward_iterator_tag`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, `contiguous_iterator`, `input_iterator`.
- Local declarations/archetypes: struct `not_forward_iterator`, alias `value_type`, alias `difference_type`, alias `iterator_concept`, struct `wrong_iterator_category`, alias `iterator_category`, struct `wrong_iterator_concept`, struct `no_predecrement`, struct `bad_predecrement`, struct `no_postdecrement`, struct `bad_postdecrement`.
- Assertion/constraint surface: 17 `static_assert` occurrences, 0 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`, `<concepts>`, `<cstddef>`.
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
- Compile success requires all 17 `static_assert` checks to evaluate as written.
