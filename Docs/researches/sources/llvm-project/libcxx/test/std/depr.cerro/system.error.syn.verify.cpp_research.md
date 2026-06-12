# Research: sources/llvm-project/libcxx/test/std/depr.cerro/system.error.syn.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated system error synopsis. It verifies expected diagnostics for deprecated system error synopsis coverage; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<system_error>`.
- Expected diagnostics include `'no_message_available' is deprecated`; `'no_stream_resources' is deprecated`; `'not_a_stream' is deprecated`; `'stream_timeout' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<system_error>`.

## Integration Points
Integrated into libc++ `test/std` under `depr.cerro`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: apple-clang && (c++03 || clang-modules-build)`. Success means clang verify matches all `expected-*` diagnostics.
