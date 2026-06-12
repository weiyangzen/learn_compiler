# Research: sources/gcc/libgfortran/intrinsics/access.c

## Purpose
This file implements the nonstandard `ACCESS` intrinsic by mapping a Fortran pathname and mode string onto the host `access(2)` API.

## Important APIs/Data Structures
The exported function is `access_func(char *name, char *mode, gfc_charlen_type, gfc_charlen_type)`. It uses `fc_strdup` to materialize a null-terminated pathname and returns either `0`, `errno`, or `-1` for local mode-parse failure.

## Control Flow
The routine parses the Fortran mode string character by character, building an `F_OK`/`R_OK`/`W_OK`/`X_OK` bitmask while ignoring blanks. Invalid mode characters short-circuit with `-1`. It then duplicates the path, calls `access`, translates success to `0` and failure to `errno`, and frees the temporary string.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, and `<unistd.h>` when `HAVE_ACCESS` is available.

## Integration Points
This wrapper is part of libgfortran’s OS-facing intrinsic set. It bridges Fortran fixed-length character arguments to C system calls and returns status in the format expected by older GNU Fortran compatibility intrinsics.

## Risks
Return conventions are mixed: invalid mode syntax yields `-1`, while system call failures yield `errno`. That is historically compatible but easy for callers and maintainers to misread. Behavior also inherits host `access(2)` caveats around effective IDs and race-prone permission checks.

## Test/Build Signals
Compilation is gated by `HAVE_ACCESS`. Useful runtime tests would cover blank-padded mode strings, mixed-case permissions, invalid mode characters, nonexistent files, and platform-specific permission semantics.
