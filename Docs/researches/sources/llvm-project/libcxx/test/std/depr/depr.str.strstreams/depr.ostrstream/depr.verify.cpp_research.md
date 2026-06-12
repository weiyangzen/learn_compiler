# Research: sources/llvm-project/libcxx/test/std/depr/depr.str.strstreams/depr.ostrstream/depr.verify.cpp

## Purpose
This diagnostic verification test documents a negative libc++ conformance case for deprecated strstream classes. It checks `depr` behavior for legacy strstream construction, members, types, or diagnostics; success is compiler or clang-verify rejection rather than executing `main`.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<strstream>`.
- Important visible symbols/data structures include `std::ostrstream`.
- Expected diagnostics include `'ostrstream' is deprecated`.

## Control Flow
The compiler drives the control flow: the test forms deprecated or removed API uses and clang-verify matches the annotated diagnostics. There is no successful runtime path expected from the annotated statements.

## Dependencies
The file depends on standard/library headers `<strstream>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.str.strstreams/depr.ostrstream`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
Diagnostic tests can become stale if wording, availability macros, or standard-mode gates change. Strstream behavior is obsolete and lifetime-sensitive, especially around buffer ownership, `freeze`, and returned character pointers.

## Test/Build Signals
Lit annotations: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX26_REMOVED_STRSTREAM`. Success means clang verify matches all `expected-*` diagnostics.
