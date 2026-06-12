# Research: sources/llvm-project/libc/src/__support/str_to_num_result.h

## Purpose
Defines the common result container returned by string-to-number conversion backends.

## Important APIs/Data Structures
`StrToNumResult<T>` contains `value`, `error`, and `parsed_len`. It provides constructors for value-only, value plus parsed length, and value plus parsed length plus error, along with `has_error()` and implicit conversion to `T`.

## Control Flow
The struct is passive data. Conversion functions populate it to report numeric value, errno-style status, and the number of consumed input characters.

## Dependencies
Depends on libc inline/config macros and `ptrdiff_t`.

## Integration Points
Shared by integer and floating-point parsers, and explicitly marked as a libc/libc++ shared interface.

## Risks
The implicit conversion to `T` can hide ignored error or length fields. Interface changes must be synchronized with libc++.

## Test/Build Signals
Build failures in string conversion targets are the main signal. Behavioral tests should assert that callers inspect `parsed_len` and `error` for partial parses and range errors.
