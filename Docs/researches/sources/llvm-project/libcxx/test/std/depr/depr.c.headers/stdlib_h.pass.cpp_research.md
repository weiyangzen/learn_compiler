# Research: sources/llvm-project/libcxx/test/std/depr/depr.c.headers/stdlib_h.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated C compatibility headers. It checks C compatibility header `stdlib.h` for availability, macro/type exposure, overload behavior, or selected runtime values using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Important visible symbols/data structures include `has_abs`, `assert / NDEBUG behavior`.
- Local helper/test functions include `test_abs`.
- Representative checks include `float,       decltype(abs((float)0))`.

## Control Flow
The flow consists of helper functions `test_abs`, `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `float,       decltype(abs((float)0))`.

## Dependencies
The file depends on standard/library headers `<stdlib.h>`, `<cassert>`, `<type_traits>`, `<utility>` and local test support headers `"test_macros.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.c.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
C compatibility headers are platform-sensitive because macros, typedefs, and overload forwarding can vary by libc and compiler.

## Test/Build Signals
Lit annotations: `UNSUPPORTED: LIBCXX-ANDROID-FIXME && target={{.+}}-android{{(eabi)?(21|22|23|24|25)}}`; `XFAIL: LLVM-LIBC-FIXME`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
