# Research: sources/linux/lib/zstd/common/error_private.c

## Purpose
`error_private.c` provides the single compiled mapping from private Zstd error enum values to human-readable strings.

## Important APIs/Data Structures
- Defines `ERR_getErrorString(ERR_enum code)`.
- Uses `ERR_enum`, `PREFIX()`, and `ZSTD_ErrorCode` values from `error_private.h` and `<linux/zstd_errors.h>`.

## Control Flow
If `ZSTD_STRIP_ERROR_STRINGS` is defined, the function ignores the code and returns a generic stripped message. Otherwise it switches over known Zstd error codes and returns a constant string, falling back to an unspecified-code string for `maxCode` or unknown values.

## Dependencies
It includes `error_private.h`, which brings in error enum definitions and helper macros.

## Integration Points
`ERR_getErrorName()` in `error_private.h` calls this function after converting a size_t error code to an enum. FSE/HUF wrappers in `entropy_common.c` expose these messages through their error-name APIs.

## Risks
The switch must be kept in sync with `linux/zstd_errors.h`; missing new enum values report as unspecified. Stripping strings changes diagnostics but not error-code semantics.

## Test/Build Signals
Compile with and without `ZSTD_STRIP_ERROR_STRINGS`. Unit tests should verify representative error codes return expected names and non-error/unknown codes return the fallback string.
