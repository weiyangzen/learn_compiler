# Research: sources/llvm-project/libcxx/test/std/depr/depr.c.headers/ciso646.compile.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated C compatibility headers. It checks C compatibility header `<ciso646>` for availability, macro/type exposure, overload behavior, or selected runtime values using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<ciso646> // removed in C++20, but still provided by libc++ as an extension`.

## Control Flow
The flow consists of compile-time declarations.

## Dependencies
The file depends on standard/library headers `<ciso646>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.c.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
C compatibility headers are platform-sensitive because macros, typedefs, and overload forwarding can vary by libc and compiler.

## Test/Build Signals
Lit annotations: `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS`. Success means the test compiles, runs, and all runtime/compile-time checks pass.
