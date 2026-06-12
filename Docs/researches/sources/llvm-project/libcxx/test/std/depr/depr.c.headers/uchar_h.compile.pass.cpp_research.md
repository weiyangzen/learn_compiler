# Research: sources/llvm-project/libcxx/test/std/depr/depr.c.headers/uchar_h.compile.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated C compatibility headers. It checks C compatibility header `<uchar.h>` for availability, macro/type exposure, overload behavior, or selected runtime values using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<uchar.h>`.
- Representative checks include `size_t, decltype(mbrtoc8((char8_t*)0, (const char*)0, (size_t)0, (mbstate_t*)0))`.

## Control Flow
The flow consists of assertion or static-assert checkpoints such as `size_t, decltype(mbrtoc8((char8_t*)0, (const char*)0, (size_t)0, (mbstate_t*)0))`.

## Dependencies
The file depends on standard/library headers `<uchar.h>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.c.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
C compatibility headers are platform-sensitive because macros, typedefs, and overload forwarding can vary by libc and compiler.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: c++03`; `XFAIL: target={{.+}}-apple-{{.+}}`; `XFAIL: LIBCXX-PICOLIBC-FIXME`; `XFAIL: LLVM-LIBC-FIXME`. Success means the test compiles, runs, and all runtime/compile-time checks pass.
