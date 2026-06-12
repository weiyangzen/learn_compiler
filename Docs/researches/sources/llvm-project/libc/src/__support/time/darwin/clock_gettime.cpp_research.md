# Research: sources/llvm-project/libc/src/__support/time/darwin/clock_gettime.cpp

## Purpose
Implements internal `clock_gettime` for Darwin using `gettimeofday`.

## Important APIs/Data Structures
Implements `internal::clock_gettime(clockid_t, timespec *)` and uses local `timeval` to populate `timespec`.

## Control Flow
The function accepts only `CLOCK_REALTIME`; other clocks return `EINVAL`. It invokes `SYS_gettimeofday`, maps failure to `EINVAL`, then converts microseconds to nanoseconds.

## Dependencies
Depends on errno/time macros, `timespec`, `timeval`, syscall support, common support, `ErrorOr`, and Darwin syscall headers.

## Integration Points
Provides the Darwin platform target for generic `clock_gettime.h` callers.

## Risks
Monotonic clocks are unsupported here. Error mapping is coarse because syscall failure always becomes `EINVAL`.

## Test/Build Signals
Tests should verify `CLOCK_REALTIME` success, unsupported clock failure, and microsecond-to-nanosecond conversion bounds.
