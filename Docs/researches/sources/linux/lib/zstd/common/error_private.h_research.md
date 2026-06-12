# Research: sources/linux/lib/zstd/common/error_private.h

## Purpose
`error_private.h` defines Zstd's private error-code encoding, checking, forwarding, and debug-reporting macros.

## Important APIs/Data Structures
- `ERR_enum` aliases `ZSTD_ErrorCode`; `PREFIX(name)` maps symbolic names to enum constants.
- `ERROR(name)` and `ZSTD_ERROR(name)` encode errors as negative enum values cast to `size_t`.
- `ERR_isError()`, `ERR_getErrorCode()`, and `ERR_getErrorName()` inspect encoded return values.
- `CHECK_V_F`, `CHECK_F`, `RETURN_ERROR_IF`, `RETURN_ERROR`, and `FORWARD_IF_ERROR` implement common error propagation patterns.

## Control Flow
Inline helpers classify codes by comparing against `ERROR(maxCode)` and recover the original enum by negating error values. Macros evaluate expressions, test `ERR_isError()`, optionally emit debug logs, force format-string syntactic checks, and return the encoded error to the caller.

## Dependencies
It includes `<linux/zstd_errors.h>` for the enum list, `compiler.h` for inline/attribute macros, `debug.h` for logging, and `zstd_deps.h` for `size_t`.

## Integration Points
This header is included by bitstream, entropy, compression, and decompression code to standardize error returns. `error_private.c` supplies the string table used by `ERR_getErrorName()`.

## Risks
The error encoding assumes normal successful sizes never compare greater than the encoded max error threshold. Macros return from the current function, so they must only be used in functions returning compatible `size_t` error codes. Variadic debug macros force format strings but do not evaluate arguments at runtime unless logging is active.

## Test/Build Signals
Tests should verify non-error sizes, each encoded error, macro forwarding behavior, and debug builds with formatted messages. Compile errors will catch misuse of variadic macros without a format string.
