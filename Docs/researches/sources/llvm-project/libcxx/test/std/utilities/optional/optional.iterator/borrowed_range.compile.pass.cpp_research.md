# Research: sources/llvm-project/libcxx/test/std/utilities/optional/optional.iterator/borrowed_range.compile.pass.cpp

## Purpose
This optional test validates the C++26 iterator/range surface for std::optional borrowed range, treating an engaged optional as a one-element range and a disengaged optional as an empty range.

## Important APIs/Data Structures
- Primary API under test: `std::optional borrowed range`.
- Direct includes: `<cassert>`, `<optional>`, `<ranges>`.
- Notable local fixtures/helpers: `T`, `optional`, `test_borrowed_range`, `ranges`.

## Control Flow
- This is a compile-only conformance test. It forms optional-related types and concepts and relies on `static_assert`/requires expressions; successful compilation is the pass condition.

## Dependencies
- Lit directives: `REQUIRES: std-at-least-c++26`; `UNSUPPORTED: libcpp-has-no-experimental-optional-iterator`.
- Header dependencies are limited to `<cassert>`, `<optional>`, `<ranges>`.
- Depends on libc++ `<optional>` behavior and the standard test support headers in the same test suite.

## Integration Points
- Lives under libc++ `std/utilities/optional`, integrating with the optional conformance suite. It exercises public `<optional>` API as a user would include it, while local test headers supply assertions, concepts, comparison probes, or hash probes. A failure usually maps to the optional implementation, comparison/hash customization machinery, iterator/ranges support, or feature-test gating.

## Risks
- Optional behavior can appear correct for simple `int` cases while still failing constrained overload participation or value-category forwarding tested here.
- Iterator tests are tied to C++26 optional-as-view work and experimental libc++ feature flags; availability gating is part of the behavior.

## Test/Build Signals
- Test kind: `compile-only pass file` in the libc++ lit suite.
- Assertion signals in source: 2 textual `static_assert` entries and 0 textual runtime `assert(` entries.
- Build gating/directives: `REQUIRES: std-at-least-c++26`; `UNSUPPORTED: libcpp-has-no-experimental-optional-iterator`.
