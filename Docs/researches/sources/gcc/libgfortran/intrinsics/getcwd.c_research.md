# Research: sources/gcc/libgfortran/intrinsics/getcwd.c

## Purpose
This file implements the `GETCWD` intrinsic, returning the current working directory in a Fortran string along with optional status.

## Important APIs/Data Structures
Exports are `getcwd_i4_sub`, `getcwd_i8_sub`, and `PREFIX(getcwd)`. The implementation uses `getcwd`, `errno`, and `xmalloc` for an ERANGE retry path.

## Control Flow
`getcwd_i4_sub` first attempts to call `getcwd` directly into the caller buffer. If that fails with `ERANGE`, it retries with a temporary buffer one byte larger, specifically to handle the case where only the terminating NUL was missing. On success it blank-fills any remaining destination space; on failure it blanks the whole output and reports `errno`. The other entry points delegate to this worker.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, `<errno.h>`, and `<unistd.h>` when `HAVE_GETCWD` is available.

## Integration Points
This file is another fixed-length-string bridge from Fortran to a common POSIX API. The one-byte-larger retry exists to preserve Fortran semantics around exact-fit destination buffers.

## Risks
Path lengths larger than the destination still fail, and behavior is process-global because the working directory is global. The ERANGE retry fixes only one narrow edge case, not arbitrary long paths.

## Test/Build Signals
Tests should cover exact-fit outputs, too-short outputs, optional status handling, and parity between the subroutine and function forms.
