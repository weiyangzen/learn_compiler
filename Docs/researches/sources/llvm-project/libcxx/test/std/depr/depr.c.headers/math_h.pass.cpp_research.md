# Research: sources/llvm-project/libcxx/test/std/depr/depr.c.headers/math_h.pass.cpp

## Purpose
This runtime conformance test documents runtime libc++ conformance for deprecated C compatibility headers. It checks C compatibility header `<math.h>` for availability, macro/type exposure, overload behavior, or selected runtime values using assertions, static assertions, small fixtures, and standard lit annotations.

## Important APIs/Data Structures
- Commented synopsis/API under test: `<math.h>`.
- Important visible symbols/data structures include `Value`, `Ambiguous`, `has_abs`, `PromoteResult`, `Arg`, `test_single_arg`, `Arg1`, `Arg2`, `test_two_args`, `U`, `Arg3`, `test_three_args`, `V`, `CallTwoArgs`.
- Local helper/test functions include `test_abs`, `test_acos`, `test_asin`, `test_atan`, `test_atan2`, `test_ceil`, `test_cos`, `test_cosh`.
- Representative checks include `decltype(abs((float)0)), float`.

## Control Flow
The flow consists of helper functions `test_abs`, `test_acos`, `test_asin`, `test_atan`, `test_atan2`, `test_ceil`, `test_cos`, `test_cosh`, `main` that constructs fixtures/spans/streams and invokes the checks, assertion or static-assert checkpoints such as `decltype(abs((float)0)), float`.

## Dependencies
The file depends on standard/library headers `<math.h>`, `<type_traits>`, `<cassert>` and local test support headers `"test_macros.h"`, `"hexfloat.h"`, `"truncate_fp.h"`, `"type_algorithms.h"`.

## Integration Points
Integrated into libc++ `test/std` under `depr/depr.c.headers`. The suffix (`pass`, `compile.pass`, `verify`, or `compile.fail`) defines whether lit runs the binary, only compiles it, verifies diagnostics, or expects compilation failure.

## Risks
C compatibility headers are platform-sensitive because macros, typedefs, and overload forwarding can vary by libc and compiler.

## Test/Build Signals
Lit annotations: `XFAIL: LLVM-LIBC-FIXME`; `ADDITIONAL_COMPILE_FLAGS(gcc): -Wno-bool-compare`. Success means the test compiles, runs, and all runtime/compile-time checks pass. The source includes `static_assert` coverage. The source includes runtime `assert` coverage.
