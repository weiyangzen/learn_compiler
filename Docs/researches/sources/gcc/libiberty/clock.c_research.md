# Research: sources/gcc/libiberty/clock.c

## Purpose
This file provides an ANSI-style `clock` fallback that approximates per-process CPU time in microseconds. It abstracts over several host timing APIs so older or unusual systems can still offer a `clock` symbol.

## Important APIs/data structures
- `clock(void)` is the exported function, though it returns `long` rather than `clock_t`.
- `GNU_HZ` is a compile-time macro that resolves the host tick frequency from `_SC_CLK_TCK`, `HZ`, or `CLOCKS_PER_SEC`.
- The implementation branches among `getrusage`, `times`, VMS-specific `times`, and a final zero-return fallback.

## Control flow
If `HAVE_GETRUSAGE` is set, the function calls `getrusage` and sums user and system time in microseconds. Otherwise, if `HAVE_TIMES` is available, it calls `times`, adds user and system ticks, and scales them by `1000000 / GNU_HZ`. A VMS-only branch interprets a different `times` structure and scales by `10000`. If none of those facilities exist, the function returns `0`.

## Dependencies
- Uses `config.h` feature tests to select timing backends.
- May include `<sys/time.h>`, `<sys/resource.h>`, `<sys/times.h>`, `<sys/param.h>`, and `<unistd.h>`.
- Relies on `getrusage`, `times`, and `sysconf` where present.

## Integration points
- `Makefile.in` lists `clock.o` under `CONFIGURED_OFILES`, so it is selected only when configure wants a replacement.
- This routine supports toolchain components that measure CPU consumption without requiring every host libc to provide a conforming `clock`.

## Risks
- Returning `long` instead of `clock_t` is called out in the source and can create ABI mismatches for strict callers.
- The fallback returns microseconds, but consumers may assume standard `CLOCKS_PER_SEC` semantics unless paired correctly.
- The final `return 0` can hide lack of timing support rather than signaling failure.
- The expression `1000000 / GNU_HZ` loses precision for tick rates that do not divide evenly into one million.

## Test/build signals
- `Makefile.in` has a dedicated rule for `clock.o` and includes it in `testlib.a`.
- Multiple host branches and feature macros are a strong signal this file exists for broad portability coverage rather than a single target.
