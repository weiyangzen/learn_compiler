# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.range/begin-end.adl.pass.cpp

## Purpose
- This runtime/compile conformance test checks `<iterator>` range access overloads for `adl` cases.
- Source-visible standard contract and comments: `Make sure that std::cbegin(x) effectively calls std::as_const(x).begin(), not x.cbegin().`; `#include <iterator>`; `struct ArrayHijacker {`; `struct ContainerHijacker {`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::cbegin`, `std::as_const`, `std::begin`, `std::end`, `std::cend`, `std::rbegin`, `std::rend`, `std::crbegin`, `std::crend`.
- Local declarations/archetypes: struct `ArrayHijacker`, struct `ContainerHijacker`, function `main`.
- Assertion/constraint surface: 1 `static_assert` occurrences, 20 runtime `assert` calls, 0 `requires` occurrences, and 0 expected diagnostic annotations.

## Control Flow
- Compile-time control flow is a sequence of positive and negative `static_assert` checks over hand-built archetypes.
- `main` invokes the test helpers and returns success when all assertions and compile-time checks pass.
- Runtime `assert` calls compare returned iterators, distances, or addresses against expected values.

## Dependencies
- Standard/library headers: `<cassert>`, `<iterator>`.
- Local test support headers: `"test_macros.h"`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Uses `test_macros.h` for dialect gates, libc++ extension checks, or constexpr/static assertion portability.
- Covers free range access functions from `<iterator>` that user containers, arrays, and initializer lists rely on.

## Risks
- Runtime assertions cover selected archetypes; untested iterator categories or cv/ref combinations may still regress.
- ADL-proofing is central; introducing unqualified calls or incomplete-type probes can re-open hijacking failures.

## Test/Build Signals
- File suffix classifies it as `runtime/compile conformance test`.
- Lit annotations: `UNSUPPORTED: c++03`.
- Compile success requires all 1 `static_assert` checks to evaluate as written.
- Runtime success requires all 20 `assert` checks to hold when executed.
