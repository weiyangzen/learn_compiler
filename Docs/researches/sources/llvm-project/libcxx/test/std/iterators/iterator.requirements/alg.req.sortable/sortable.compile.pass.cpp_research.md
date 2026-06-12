# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/alg.req.sortable/sortable.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the C++20 algorithm requirement concept `sortable` and its constraints.
- Source-visible standard contract and comments: `template<class I, class R = ranges::less, class P = identity>`; `concept sortable = see below;                            // since C++20`; `#include <iterator>`; `using CompInt = bool(*)(int, int);`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::ranges::less`, `std::permutable`, `std::indirect_strict_weak_order`, `std::sortable`, `std::projected`, `ranges::less`, `permutable`, `sortable`, `projected`.
- Local declarations/archetypes: alias `CompInt`, alias `CompDefault`, alias `AllConstraintsSatisfied`, struct `Foo`, alias `Proj`, alias `NotPermutable`, struct `Empty`, alias `NoIndirectStrictWeakOrder`.
- Assertion/constraint surface: 20 `static_assert` occurrences, 0 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<iterator>`, `<functional>`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.

## Risks
- The main signal is compile-time constraint satisfaction, so behavior regressions can escape if signatures still instantiate.
- Concept definitions are sensitive to common-reference, callable, and proxy-reference corner cases.

## Test/Build Signals
- File suffix classifies it as `compile-only conformance test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Compile success requires all 20 `static_assert` checks to evaluate as written.
