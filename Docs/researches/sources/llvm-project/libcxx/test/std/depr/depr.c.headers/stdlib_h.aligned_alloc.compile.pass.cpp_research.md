# Research: sources/llvm-project/libcxx/test/std/depr/depr.c.headers/stdlib_h.aligned_alloc.compile.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated C compatibility headers. It checks C compatibility header `stdlib.h` for availability, macro/type exposure, overload behavior, or selected runtime values using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Important visible symbols/data structures include `assert / NDEBUG behavior`.
- Representative checks include `std::is_same<decltype(aligned_alloc(1, 0)), void*>::value, ""`.

## Control Flow
The flow consists of assertion or static-assert checkpoints such as `std::is_same<decltype(aligned_alloc(1, 0)), void*>::value, ""`.

## Dependencies
The file depends on standard/library headers `<stdlib.h>`, `<type_traits>`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.c.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
C compatibility headers are platform-sensitive because macros, typedefs, and overload forwarding can vary by libc and compiler.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03, c++11, c++14`; `XFAIL: target={{.+}}-apple-macosx10.{{(13|14)(.0)?}}`; `XFAIL: target={{.+}}-windows-{{.+}}`; `XFAIL: target={{.+}}-android{{(eabi)?(21|22|23|24|25|26|27)}}`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
