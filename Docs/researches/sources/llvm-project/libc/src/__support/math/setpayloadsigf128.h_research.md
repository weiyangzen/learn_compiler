# Research: sources/llvm-project/libc/src/__support/math/setpayloadsigf128.h

## Purpose
`sources/llvm-project/libc/src/__support/math/setpayloadsigf128.h` implements `setpayloadsigf128(float128 *res, float128 pl)`, the type-specific payload-setting helper for constructing a signaling NaN result from a payload value.

## Important APIs/Data Structures
The public API is `LIBC_INLINE int setpayloadsigf128(float128 *res, float128 pl)`. It forwards to `fputil::setpayload</*IsSignaling=*/true>(*res, pl)` and casts the boolean-like result to `int`. No local payload encoding tables are defined. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is available via the float128 type header.

## Control Flow
The function dereferences `res`, delegates payload validation and bit construction to FPUtil, and returns the status code. Any details about payload range, NaN quiet/signaling bit placement, and result mutation are owned by `BasicOperations.h`.

## Dependencies
The direct dependencies are `src/__support/FPUtil/BasicOperations.h` and `src/__support/macros/config.h`, plus type support headers for bfloat16, float16, and float128 variants.

## Integration Points
This header backs libc's `setpayload*` family and shares backend behavior with `setpayloadsig*`. It is a signature adapter around the generic FPUtil payload routine.

## Risks
The wrapper assumes `res` is non-null and does not validate it locally. Payload semantics are precision-specific, so type gates and FPUtil specialization coverage are important. The signaling variant must preserve the `IsSignaling=true` template argument to avoid quietly changing API behavior.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should verify success and failure status, payload bit preservation, quiet versus signaling NaN construction, and optional-type builds for float16 and float128.
