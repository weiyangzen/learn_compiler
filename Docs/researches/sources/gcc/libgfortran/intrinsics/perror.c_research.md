# Research: sources/gcc/libgfortran/intrinsics/perror.c

## Purpose
This file implements the `PERROR` intrinsic by forwarding a Fortran string prefix to the C library `perror`.

## Important APIs/Data Structures
The only export is `perror_sub(char *string, gfc_charlen_type string_len)`. It uses `fc_strdup` to create a null-terminated prefix.

## Control Flow
The routine duplicates the Fortran string, calls `perror(str)`, and frees the temporary buffer. All actual formatting and `errno` interpretation are delegated to the C library.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, and the host `perror`.

## Integration Points
This is part of the errno-reporting compatibility set alongside `GERROR` and `IERRNO`, but unlike `GERROR` it writes directly to the process stderr stream.

## Risks
Output format and localization are host-defined because `perror` owns the rendering. The intrinsic also has side effects on stderr rather than returning a string.

## Test/Build Signals
Tests need stderr capture to verify output, and should be driven by known failing system calls to set `errno`.
