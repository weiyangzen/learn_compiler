# Research: sources/llvm-project/libcxx/include/__support/ibm/nanosleep.h

## Purpose

Implements a z/OS fallback for `nanosleep()` by validating a `timespec`, sleeping whole seconds with `sleep()`, and sleeping remaining fractional time with `usleep()`.

## Important APIs and Data Structures

- Types and traits: `timespec`
- Functions/operators/helpers: `nanosleep`, `usleep`

## Control Flow

The fallback validates `tv_sec` and `tv_nsec`, normalizes nanoseconds to microseconds, performs whole-second sleep first, records remaining seconds on interruption, then calls `usleep()` for the fractional portion. If `usleep()` fails, the remaining fractional request is copied back because `usleep()` does not report a precise remainder.

## Dependencies

Direct includes are `<unistd.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SUPPORT_IBM_NANOSLEEP_H`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by libc++ platform support on z/OS, especially chrono, locale, and thread sleep facilities that expect POSIX-like names even when the system C library lacks them.

## Risks

Platform assumptions are the main risk: z/OS availability, ABI types such as `timespec64`, and exact semantics of `sleep`, `usleep`, locale categories, or assembler constraints must stay aligned with IBM system headers.

## Test and Build Signals

Build signals are z/OS-target libc++ header builds and platform tests for chrono time, sleeps, and locale creation/destruction. Runtime signals include valid negative-input handling, interruption/remainder behavior, and locale APIs linking on `__MVS__`.
