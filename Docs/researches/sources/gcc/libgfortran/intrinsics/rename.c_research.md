# Research: sources/gcc/libgfortran/intrinsics/rename.c

## Purpose
Provides libgfortran implementations of the `RENAME` intrinsic as both subroutine and function forms for 4-byte and 8-byte integer status values.

## Important APIs and Data Structures
- `rename_internal(...)`: helper that converts Fortran character arguments to C strings, calls `rename(2)`, and maps failures to `errno`.
- `rename_i4_sub`, `rename_i8_sub`: subroutine entry points that optionally store a status code.
- `rename_i4`, `rename_i8`: function forms returning the status code directly.

## Control Flow
Each public entry point delegates to `rename_internal`. The helper duplicates the two Fortran path arguments with `fc_strdup`, performs the host rename, frees both temporary strings, and returns `0` on success or `errno` on failure. The subroutine forms only write `STATUS` when the optional argument is present.

## Dependencies
- `libgfortran.h` for `fc_strdup`, integer typedefs, and export macros.
- `<errno.h>` and the host `rename` libc call.

## Integration Points
The file is a thin bridge between Fortran CHARACTER arguments and POSIX path APIs. It participates in the runtime ABI through the exported symbol set and depends on frontend lowering to choose the correct 4-byte or 8-byte status variant.

## Risks
- Path handling depends on `fc_strdup`, so embedded NUL bytes in Fortran strings are not meaningful to the host call.
- Errors are collapsed to `errno`, which is portable enough for runtime use but not normalized across operating systems.
- There is no feature guard; portability depends on `rename` being available in the target C library.

## Test/Build Signals
The lack of compile-time guards suggests this file is expected on all supported hosts. Useful checks include success/failure status propagation, optional `STATUS` omission, and trailing-blank trimming behavior in `fc_strdup`.
