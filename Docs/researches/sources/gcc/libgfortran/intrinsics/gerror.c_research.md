# Research: sources/gcc/libgfortran/intrinsics/gerror.c

## Purpose
This file implements the g77 `GERROR` intrinsic, exposing the message corresponding to the current `errno`.

## Important APIs/Data Structures
The exported routine is `PREFIX(gerror)(char *msg, gfc_charlen_type msg_len)`. It uses `gf_strerror` to populate or source an error string and then blank-pads the Fortran destination.

## Control Flow
The function asks `gf_strerror(errno, msg, msg_len)` for an error message. Because `gf_strerror` may or may not use the caller buffer directly, the routine checks whether the returned pointer aliases `msg`; if not, it copies the returned message in explicitly. It then blank-fills any remaining Fortran character space.

## Dependencies
It depends on `libgfortran.h`, `<errno.h>`, `<string.h>`, and the runtime helper `gf_strerror`.

## Integration Points
This is part of the errno-oriented compatibility intrinsic family alongside `IERRNO` and `PERROR`. It centralizes the Fortran fixed-length string handling around `gf_strerror`.

## Risks
The behavior inherits thread-local or global `errno` semantics from the host. Message text is platform-dependent and may change with locale or libc, so only structural behavior is stable.

## Test/Build Signals
Tests should set known `errno` values via failing system calls, verify blank-padding, and confirm truncation behavior with short destination strings.
