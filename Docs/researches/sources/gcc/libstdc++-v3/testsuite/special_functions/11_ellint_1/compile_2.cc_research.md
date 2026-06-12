# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/11_ellint_1/compile_2.cc

## Purpose
This file checks the `<math.h>` global-name declarations for the first-kind elliptic integral API.

## Important APIs and Data Structures
- Global `ellint_1`, `ellint_1f`, and `ellint_1l`.
- `atan2` from `<math.h>` provides the amplitude input.

## Control Flow
`test01()` initializes `k` and `phi` for all three floating-point types and issues unqualified calls. Compilation success is the sole requirement.

## Dependencies
- `<math.h>`.
- C++11 compile-only DejaGNU directives.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
The test covers the C-style include path and global namespace exposure that some downstream code may still depend on.

## Risks
- It is sensitive to header export policy changes rather than numeric behavior.
- No runtime checks are performed.

## Test/Build Signals
- The use of `atan2` without `std::` is the key signal that this is validating the C-header surface rather than the `<cmath>` wrappers.

