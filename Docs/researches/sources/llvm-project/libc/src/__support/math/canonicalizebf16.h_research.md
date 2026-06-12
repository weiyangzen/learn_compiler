# Research: sources/llvm-project/libc/src/__support/math/canonicalizebf16.h

## Purpose
Provides the bfloat16 variant of the C canonicalize operation through fputil.

## Important APIs/Data Structures
Exports `LIBC_INLINE constexpr int canonicalizebf16(bfloat16 *cx, const bfloat16 *x)` and calls `fputil::canonicalize(*cx, *x)`.

## Control Flow
There is no local branching. The output and input pointers are dereferenced and passed to the shared canonicalization helper, which writes the canonical value and returns the status code.

## Dependencies
Depends on `FPUtil/BasicOperations.h` and config macros. It includes the relevant type macro/header.

## Integration Points
This header is a typed backend for public canonicalize-family functions and keeps the API shape consistent across floating formats.

## Risks
The wrapper assumes non-null pointers just like the C API contract; local code does not validate them. Behavior for signaling NaNs, unsupported formats, or canonical encodings is owned by `fputil::canonicalize`.

## Test/Build Signals
Build signals are constexpr-friendly compilation for bfloat16. Test signals include ordinary values, infinities, quiet/signaling NaNs, non-canonical encodings where applicable, and null-pointer behavior at the caller/API layer if specified.
