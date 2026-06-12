# Research: sources/gcc/libgfortran/intrinsics/signal.c

## Purpose
Implements legacy g77-style `SIGNAL` and `ALARM` intrinsics, including procedure-valued and integer-valued handler variants and 4-byte/8-byte status forms.

## Important APIs and Data Structures
- `signal_sub`, `signal_sub_int`, `signal_func`, `signal_func_int`: wrappers around `signal(2)`.
- `alarm_sub_i4`, `alarm_sub_i8`, `alarm_sub_int_i4`, `alarm_sub_int_i8`: wrappers around `signal(SIGALRM, ...)` plus `alarm(2)`.
- `intptr_t` conversions are used to shuttle function-pointer values through integer arguments.

## Control Flow
`SIGNAL` forms either install the handler and optionally return the prior handler cast to integer, or return it directly via the function form. `ALARM` forms first install a SIGALRM handler and then schedule the alarm, returning the previous alarm value when `STATUS` is present. If platform support is absent, the file sets `errno = ENOSYS` and reports `-1`.

## Dependencies
- `libgfortran.h` for export macros and integer types.
- `<signal.h>`, `<unistd.h>`, `<errno.h>`, and `<inttypes.h>`.
- Build-time feature macros such as `SIGALRM` and `HAVE_ALARM`.

## Integration Points
These symbols exist mainly for backward compatibility with older GNU Fortran and g77 code. Frontend lowering must choose between procedure and integer handler entry points based on the Fortran interface used.

## Risks
- Casting between integers and function pointers is inherently nonportable, even with `intptr_t`, and depends on platform ABI behavior.
- `signal()` semantics differ across systems, especially regarding handler reset behavior.
- Missing-platform branches report `ENOSYS`, but callers still need to interpret partially completed state carefully.

## Test/Build Signals
Strong build signals are the feature guards around `alarm` support. Runtime checks should cover status returns, procedure vs. integer handler forms, and unsupported-platform behavior where the intrinsics must fail cleanly rather than crash.
