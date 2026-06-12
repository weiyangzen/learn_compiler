# Research: sources/gcc/libgfortran/intrinsics/link.c

## Purpose
This file implements the `LINK` intrinsic, creating a hard link between two paths.

## Important APIs/Data Structures
`link_internal` does the real work, and the file exports `link_i4_sub`, `link_i8_sub`, `link_i4`, and `link_i8`. It uses `fc_strdup` for both input paths and returns `0` or `errno`.

## Control Flow
The worker duplicates both Fortran strings as null-terminated C paths, calls `link`, frees both temporary buffers, and returns either success or `errno`. The subroutine forms write that status to an optional output argument; the function forms return it.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, `<unistd.h>`, and `HAVE_LINK`.

## Integration Points
This is a conventional libgfortran OS-wrapper intrinsic, following the same status-translation pattern as `CHDIR`, `HOSTNM`, and similar files.

## Risks
Hard-link semantics are host- and filesystem-dependent. Errors are returned numerically with no local differentiation between parse/path issues and underlying OS policy failures.

## Test/Build Signals
Tests should cover success on writable filesystems, existing destination paths, cross-filesystem failures, and blank-padded path arguments.
