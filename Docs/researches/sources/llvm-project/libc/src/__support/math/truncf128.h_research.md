# Research: sources/llvm-project/libc/src/__support/math/truncf128.h

## Purpose
provides the `float128` implementation of `truncf128`, truncating toward zero while preserving libc floating-point behavior.

## Important APIs/Data Structures
`math::truncf128(float128 x)` is the exported inline/constexpr function and returns either a compiler builtin result or `fputil::trunc(x)`.

- Includes: `"include/llvm-libc-types/float128.h"`, `"src/__support/FPUtil/NearestIntegerOperations.h"`, `"src/__support/macros/config.h"`.
- Visible symbols detected in this file: `truncf128`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT128`.

## Control Flow
Compile-time preprocessor checks choose the builtin path for supported non-constexpr builds; otherwise the wrapper delegates to `fputil::trunc`. Runtime control flow is otherwise a single return.

## Dependencies
It depends on `FPUtil/NearestIntegerOperations.h`, libc config macros, and format-specific type/cast or CPU feature headers for optional formats.

## Integration Points
This header supplies the implementation behind the public `truncf128` entrypoint and shares nearest-integer semantics with other rounding functions.

## Risks
Risks include builtin behavior mismatching `fputil` on edge cases, missing fast-float16 guards, optional type availability, and preserving signed zero/NaN payload behavior.

## Test/Build Signals
Signals include public trunc tests for signed zero, NaN, infinities, already-integral values, halfway values, subnormals, and builds with builtin and fallback paths.
