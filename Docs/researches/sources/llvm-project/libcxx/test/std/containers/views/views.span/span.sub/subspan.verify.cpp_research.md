# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.sub/subspan.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for std::span subview operations. It checks the `subspan` subview API, including returned data pointers, extents, sizes, and rejected invalid bounds where applicable; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<span>`.
- Important visible symbols/data structures include `std::span`.
- Local helper/test functions include `f`.

## Control Flow
The flow consists of helper functions `f`.

## Dependencies
The file depends on standard/library headers `<span>`, `<cstddef>`.

## Integration Points
Integrated into libc++ `test/std` under `containers/views/views.span/span.sub`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Span coverage is sensitive to constexpr support, extent arithmetic, iterator category/concept conformance, and empty-span pointer behavior. Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `ADDITIONAL_COMPILE_FLAGS: -Xclang -verify-ignore-unexpected=warning`. Success means clang verify matches all `expected-*` diagnostics.
