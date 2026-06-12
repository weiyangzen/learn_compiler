# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.primitives/range.iter.ops/range.iter.ops.advance/constraints.verify.cpp

## Purpose
- This verify diagnostic test covers the `std::ranges::advance` overload exercised by `constraints`.
- Source-visible standard contract and comments: `ranges::advance`; `Make sure we're SFINAE-friendly when the template argument constraints are not met.`; `#include <iterator>`; `std::ranges::advance(p, 5); // expected-error {{no matching function for call}}`.

## Important APIs/Data Structures
- Primary API and concept names observed in the source: `std::unique_ptr`, `std::ranges::advance`, `ranges::advance`.
- Local declarations/archetypes: function `proper_constraints`.
- Assertion/constraint surface: 0 `static_assert` occurrences, 0 runtime `assert` calls, 0 `requires` occurrences, and 3 expected diagnostic annotations.

## Control Flow
- The file intentionally forms invalid calls and relies on `expected-error` / `expected-note` annotations from the lit verify mode.

## Dependencies
- Standard/library headers: `<iterator>`, `<memory>`.
- Local test support headers: `"test_iterators.h"`.

## Integration Points
- Runs as part of the libc++ standard conformance tests under the iterator test tree.
- Shares iterator archetypes from `test_iterators.h`, so failures may indicate either `<iterator>` behavior or archetype compatibility.
- Exercises C++20 ranges customization points that algorithms and range adaptors depend on for iterator movement and measurement.

## Risks
- Expected diagnostics are intentionally fragile against wording and overload-resolution changes.
- Sized-sentinel fast paths and bidirectional negative counts can diverge from the linear iterator paths.

## Test/Build Signals
- File suffix classifies it as `verify diagnostic test`.
- Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
- Verify-mode success requires 3 expected diagnostics to match the annotated invalid calls.
