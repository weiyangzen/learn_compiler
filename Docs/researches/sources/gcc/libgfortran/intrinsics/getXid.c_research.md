# Research: sources/gcc/libgfortran/intrinsics/getXid.c

## Purpose
This file wraps process-identity system calls such as `getgid`, `getpid`, and `getuid` for Fortran use.

## Important APIs/Data Structures
Depending on target feature macros, it exports `PREFIX(getgid)`, `PREFIX(getpid)`, and `PREFIX(getuid)`, each returning `GFC_INTEGER_4`.

## Control Flow
Each enabled wrapper simply calls the corresponding host function and returns its result. MinGW support aliases `getpid` through `<process.h>`.

## Dependencies
It depends on `libgfortran.h`, optional `<unistd.h>`, and MinGW `<process.h>` support for `getpid`.

## Integration Points
This file is part of the OS-introspection compatibility intrinsic set and relies entirely on preprocessor gating to emit only the routines supported on the host.

## Risks
The wrappers expose host process identifiers directly without widening or validation. Availability differs across targets, so callers or build scripts must tolerate missing symbols when the corresponding host API is absent.

## Test/Build Signals
Build signals are `HAVE_GETGID`, `HAVE_GETPID`, and `HAVE_GETUID`. Runtime tests only need to verify that returned values match the host process identity.
