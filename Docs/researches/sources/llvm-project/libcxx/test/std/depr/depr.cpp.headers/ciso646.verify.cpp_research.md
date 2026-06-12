# Research: sources/llvm-project/libcxx/test/std/depr/depr.cpp.headers/ciso646.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated C++ compatibility headers. It verifies wrapper header `<ciso646>` emits the expected libc++ deprecation/removal diagnostics; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<ciso646>`.

## Control Flow
The flow consists of compile-time declarations.

## Dependencies
The file depends on standard/library headers `<ciso646>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.cpp.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`; `UNSUPPORTED: clang-modules-build`; `XFAIL: *`. Success means clang verify matches all `expected-*` diagnostics.
