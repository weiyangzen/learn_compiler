# Research: sources/gcc/libgfortran/intrinsics/umask.c

## Purpose
Implements the `UMASK` intrinsic in both subroutine and function forms for 4-byte and 8-byte integers.

## Important APIs and Data Structures
- `umask_i4_sub`, `umask_i8_sub`: set the process umask and optionally return the previous value.
- `umask_i4`, `umask_i8`: function forms returning the previous mask directly.

## Control Flow
Each subroutine casts the incoming Fortran integer to `mode_t`, calls the host `umask`, and if the optional `OLD` argument is present stores the returned previous mask after casting it back to the requested Fortran kind. Function forms are thin wrappers around the corresponding subroutine.

## Dependencies
- `libgfortran.h` for types and export macros.
- `<sys/stat.h>` when available.

## Integration Points
This file is another process-environment bridge intrinsic. Because `umask` changes global process state, callers outside Fortran can observe the side effect immediately.

## Risks
- Narrowing casts between Fortran integers and `mode_t` are unchecked.
- `umask` affects the whole process, so asynchronous or multi-language use can create surprising interactions.

## Test/Build Signals
Testing should confirm old-mask return values, 4-byte vs. 8-byte consistency, and process-wide side effects on subsequently created files. Build behavior depends only on the presence of `<sys/stat.h>` and `umask`.
