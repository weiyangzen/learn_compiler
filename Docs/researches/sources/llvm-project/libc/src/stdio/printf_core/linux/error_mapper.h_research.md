# Research: sources/llvm-project/libc/src/stdio/printf_core/linux/error_mapper.h

## Purpose

`linux/error_mapper.h` maps printf-core internal errors to POSIX/Linux errno values with more specificity than the generic mapper.

## Important APIs/data structures

The main API is `internal_error_to_errno(int internal_error)`. It maps file errors to `EIO`, null write pointers to `EINVAL`, integer overflow to `ERANGE`/`EOVERFLOW`, allocation to `ENOMEM`, and wide-character conversion errors to `EILSEQ`.

## Control flow

The mapper passes through positive system errors in the expected range, returns zero for `WRITE_OK`, and switches on negated internal error constants for printf-specific failures.

## Dependencies

It depends on errno macros, printf core structures, and the common error-mapper declaration header.

## Integration points

Public printf wrappers use this function to set `libc_errno` after `printf_main`, stream flushing, allocation, or conversion failures on Linux builds.

## Risks

Risks include sign convention mistakes when passing `ErrorOr` errors versus internal negative codes, and behavior changes if new internal error constants are added without updating the mapper.

## Test/build signals

Build signals are Linux printf target compilation. Test signals include simulated file write errors, `%n` null pointer errors, allocation failures, overflow, and illegal wide-character conversions producing the expected errno.
