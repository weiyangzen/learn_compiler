# Research: sources/gcc/libgfortran/intrinsics/symlnk.c

## Purpose
Implements the nonstandard `SYMLNK` intrinsic, creating symbolic links from Fortran CHARACTER path arguments.

## Important APIs and Data Structures
- `symlnk_internal(...)`: helper that duplicates the source and target paths, calls `symlink(2)`, and maps failure to `errno`.
- `symlnk_i4_sub`, `symlnk_i8_sub`: subroutine forms with optional status.
- `symlnk_i4`, `symlnk_i8`: function forms returning the status code.

## Control Flow
When `HAVE_SYMLINK` is enabled, all public entry points delegate to the helper. The helper converts both Fortran strings to null-terminated C strings, invokes `symlink`, frees the temporaries, and returns `0` or `errno`. Subroutine variants write the status only if the optional argument is present.

## Dependencies
- `libgfortran.h` for `fc_strdup`, integer typedefs, and export macros.
- `<unistd.h>` and `<errno.h>`.
- `HAVE_SYMLINK` compile-time guard.

## Integration Points
This file is analogous to `rename.c` and `unlink.c`, forming part of the runtime’s filesystem intrinsic bridge layer. The frontend chooses integer-kind-specific entry points.

## Risks
- On platforms without symbolic-link support, the entire implementation is omitted, so callers must only reference it when configured.
- Errors are surfaced as raw `errno` values, which vary by host.

## Test/Build Signals
The key build signal is the `HAVE_SYMLINK` guard. Runtime checks should cover successful link creation, existing-target failures, optional `STATUS`, and correct trimming/copying of Fortran CHARACTER paths.
