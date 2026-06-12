# Research: sources/llvm-project/libc/src/__support/math/totalordermagf128.h

## Purpose
provides the `float128` implementation of `totalordermagf128`, comparing two pointed-to floating values under total order by magnitude.

## Important APIs/Data Structures
`math::totalordermagf128(const float128 *x, const float128 *y)` dereferences both arguments and returns `int(fputil::totalordermag(*x, *y))`.

- Includes: `"include/llvm-libc-types/float128.h"`, `"src/__support/FPUtil/BasicOperations.h"`, `"src/__support/macros/config.h"`.
- Visible symbols detected in this file: `totalordermagf128`.
- Feature/config gates present: `LIBC_TYPES_HAS_FLOAT128`.

## Control Flow
The function is constexpr and branchless in this wrapper: it dereferences the two pointers, delegates the ordering predicate to `fputil`, casts the boolean result to `int`, and returns it.

## Dependencies
It depends on `FPUtil/BasicOperations.h` and format-specific type/feature headers for bfloat16, float16, or float128 variants.

## Integration Points
This header backs the public C math `totalordermagf128` entrypoint while preserving the C API shape that accepts pointers rather than values.

## Risks
Risks include null pointer misuse by callers, feature-gated formats not being available, and correctness depending entirely on the shared `fputil` ordering implementation for NaN payload/sign semantics.

## Test/Build Signals
Test signals should include NaNs, signed zeros, infinities, equal magnitudes with opposite signs, pointer ABI tests, constexpr builds where applicable, and feature-guarded builds for optional formats.
