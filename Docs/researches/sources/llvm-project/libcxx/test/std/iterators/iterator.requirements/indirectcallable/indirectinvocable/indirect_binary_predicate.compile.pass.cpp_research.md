# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/indirectcallable/indirectinvocable/indirect_binary_predicate.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the indirect callable concept or alias `indirect_binary_predicate` over readable iterators and callables.
- Source-visible standard contract and comments: `template<class F, class I1, class I2>`; `concept indirect_binary_predicate;`; `#include <iterator>`; `using It1 = IndirectlyReadable<struct Token1>;`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::iter_value_t`, `std::iter_reference_t`, `std::iter_common_reference_t`, `std::indirect_binary_predicate`, `std::less`, `iter_value_t`, `iter_reference_t`, `iter_common_reference_t`, `indirectly_readable`.
- Local declarations/archetypes: alias `It1`, alias `It2`, template declaration, struct `GoodPredicate`, function `operator`, struct `NotIndirectlyReadable`, struct `BadPredicate1`, struct `BadPredicate2`, struct `BadPredicate3`, struct `BadPredicate4`, struct `BadPredicate5`, struct `GoodPredicate6`.
- Assertion/constraint surface: 13 `static_assert` occurrences, 0 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<functional>`, `<iterator>`, `<type_traits>`.
- Local test support headers: `"indirectly_readable.h"`, `"test_macros.h"`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Uses `test_macros.h` for dialect gates, libc++ extension checks, or constexpr/static assertion portability.
- Connects to local readable/writable helper archetypes for proxy, reference, and callable constraint coverage.

## Risks
- The main signal is compile-time constraint satisfaction, so behavior regressions can escape if signatures still instantiate.
- ADL-proofing is central; introducing unqualified calls or incomplete-type probes can re-open hijacking failures.
- Concept definitions are sensitive to common-reference, callable, and proxy-reference corner cases.

## Test/Build Signals
- File suffix classifies it as `compile-only conformance test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Compile success requires all 13 `static_assert` checks to evaluate as written.
