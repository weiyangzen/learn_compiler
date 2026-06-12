# Research: sources/llvm-project/libcxx/test/std/depr/depr.str.strstreams/depr.strstreambuf/depr.verify.cpp

## Purpose
This negative compile test verifies diagnostics for <strstream> in the deprecated strstream conformance area. It is intended to fail in specific annotated ways under libc++ verify testing.

## Important APIs/data structures
Primary APIs/data structures: `std::strstreambuf`, `std::strstream`. Standard headers under test or support: `<strstream>`.

## Control flow
The verify harness matches annotated `expected-*` comments against compiler diagnostics instead of relying on runtime execution.

## Dependencies
Includes: <strstream>. Lit directives: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX26_REMOVED_STRSTREAM.

## Integration points
Integrated as a libc++ `deprecated strstream conformance` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. The test relies on libc++ strstream resurrection/deprecation flags to keep removed or deprecated APIs available in modern modes.

## Risks
Deprecated `strstream` behavior is fragile because ownership, null termination, and `freeze` state affect buffer lifetime and leak risk. Verify tests are brittle when compiler diagnostic wording or line mapping changes; annotations must remain aligned with the failing expressions.

## Test/build signals
Lit/build directives: ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX26_REMOVED_STRSTREAM. Negative-test signal: 1 expected diagnostic annotation(s) must match compiler output.
