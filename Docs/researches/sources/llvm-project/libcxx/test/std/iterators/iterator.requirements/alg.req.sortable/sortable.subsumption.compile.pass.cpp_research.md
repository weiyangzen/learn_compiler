# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/alg.req.sortable/sortable.subsumption.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the C++20 algorithm requirement concept `sortable.subsumption` and its constraints.
- Source-visible standard contract and comments: `template<class I, class R = ranges::less, class P = identity>`; `concept sortable = see below;                            // since C++20`; `#include <iterator>`; `template <class I, class R, class P> void test_subsumption() requires std::permutable<I>;`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::permutable`, `std::indirect_strict_weak_order`, `std::projected`, `std::sortable`, `std::ranges::less`, `std::identity`, `ranges::less`, `permutable`, `sortable`, `projected`.
- Local declarations/archetypes: template declaration.
- Assertion/constraint surface: 1 `static_assert` occurrences, 0 runtime `assert` calls, 3 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- A `constexpr` test routine exercises the API so the same path can be checked during constant evaluation.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.
- Overloaded `test_subsumption` functions force the target concept to be the most constrained viable overload.

## Dependencies
- Standard/library headers: `<iterator>`, `<functional>`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Exercises concept subsumption through overload resolution rather than runtime behavior.

## Risks
- The main signal is compile-time constraint satisfaction, so behavior regressions can escape if signatures still instantiate.
- Subsumption tests depend on overload ordering; a logically equivalent concept spelling can still change overload selection.
- Concept definitions are sensitive to common-reference, callable, and proxy-reference corner cases.

## Test/Build Signals
- File suffix classifies it as `compile-only conformance test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Compile success requires all 1 `static_assert` checks to evaluate as written.
