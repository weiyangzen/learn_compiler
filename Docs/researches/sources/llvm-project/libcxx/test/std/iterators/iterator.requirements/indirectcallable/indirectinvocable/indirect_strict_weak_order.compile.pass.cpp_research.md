# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/indirectcallable/indirectinvocable/indirect_strict_weak_order.compile.pass.cpp

## Purpose
- This compile-only conformance test validates the indirect callable concept or alias `indirect_strict_weak_order` over readable iterators and callables.
- Source-visible standard contract and comments: `template<class F, class I1, class I2 = I1>`; `concept indirect_strict_weak_order;`; `#include <concepts>`; `#include <iterator>`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::iter_value_t`, `std::iter_reference_t`, `std::iter_common_reference_t`, `std::indirect_strict_weak_order`, `std::less`, `iter_value_t`, `iter_reference_t`, `iter_common_reference_t`, `indirectly_readable`.
- Local declarations/archetypes: alias `It1`, alias `It2`, template declaration, struct `GoodOrder`, function `operator`, struct `NotIndirectlyReadable`, struct `BadOrder1`, struct `BadOrder2`, struct `BadOrder3`, struct `BadOrder4`, struct `BadOrder5`, struct `GoodOrder6`.
- Assertion/constraint surface: 13 `static_assert` occurrences, 0 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<concepts>`, `<functional>`, `<iterator>`.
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
