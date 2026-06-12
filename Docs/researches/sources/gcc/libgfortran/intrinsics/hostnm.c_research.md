# Research: sources/gcc/libgfortran/intrinsics/hostnm.c

## Purpose
This file implements the `HOSTNM` intrinsic, returning the local host/computer name and optional status.

## Important APIs/Data Structures
Internal work happens in `hostnm_0`, with exports `hostnm_i4_sub`, `hostnm_i8_sub`, and `hostnm`. On MinGW it synthesizes `gethostname` behavior with `GetComputerName`.

## Control Flow
`hostnm_0` blank-fills the caller buffer, chooses a request length capped by both the local temporary buffer and the Fortran destination size plus one, then calls `gethostname`. On success it copies characters until NUL or destination exhaustion; on failure it returns `errno`. The wrappers only adapt status/result type shape.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, `<string.h>`, optional `<unistd.h>`, `<limits.h>`, and Windows system APIs when native `gethostname` is missing.

## Integration Points
This wrapper normalizes host-name retrieval across POSIX and Windows-like environments for Fortran callers. The optional-status and function/subroutine pair follow the common libgfortran intrinsic pattern.

## Risks
Hostname semantics are platform-defined and may yield truncated names. The Windows fallback intentionally avoids WinSock and therefore may not return the same value socket APIs would use.

## Test/Build Signals
Build signals are `HAVE_GETHOSTNAME` and MinGW-specific branches. Runtime tests should verify truncation behavior, blank-padding, and status reporting on both success and failure paths.
