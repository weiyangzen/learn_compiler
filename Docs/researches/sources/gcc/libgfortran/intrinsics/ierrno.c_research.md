# Research: sources/gcc/libgfortran/intrinsics/ierrno.c

## Purpose
This file implements the `IERRNO` intrinsic by exposing the current `errno` value.

## Important APIs/Data Structures
The exported functions are `ierrno_i4(void)` and `ierrno_i8(void)`, both reading `errno`.

## Control Flow
Each function simply casts the current `errno` to the requested integer kind and returns it.

## Dependencies
It depends on `libgfortran.h` and `<errno.h>`.

## Integration Points
This is the numeric companion to `GERROR` and `PERROR`. It relies on the host’s `errno` model, which is typically thread-local.

## Risks
Because `errno` is only meaningful immediately after a failing C/OS call, callers can easily observe stale values. The file itself adds no synchronization or normalization.

## Test/Build Signals
Tests should force a known failing system call and verify both integer-kind variants report the same code.
