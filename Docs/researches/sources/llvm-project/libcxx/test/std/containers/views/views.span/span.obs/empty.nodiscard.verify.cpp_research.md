# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.obs/empty.nodiscard.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for std::span observers. It checks the `empty.nodiscard` observer contract for default, empty, static-extent, and populated spans; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<span>`.
- Important visible symbols/data structures include `std::span`.
- Local helper/test functions include `empty`, `test`.
- Expected diagnostics include `ignoring return value of function declared with 'nodiscard' attribute`; `ignoring return value of function declared with 'nodiscard' attribute`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<span>`.

## Integration Points
Integrated into libc++ `test/std` under `containers/views/views.span/span.obs`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Span coverage is sensitive to constexpr support, extent arithmetic, iterator category/concept conformance, and empty-span pointer behavior. Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Success means clang verify matches all `expected-*` diagnostics.
