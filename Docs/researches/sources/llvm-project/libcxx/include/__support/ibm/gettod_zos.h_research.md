# Research: sources/llvm-project/libcxx/include/__support/ibm/gettod_zos.h

## Purpose

Provides the z/OS-specific monotonic time shim used when POSIX `gettimeofday()` style support is unavailable. It converts IBM mainframe clock values into `timespec64` seconds and nanoseconds for libc++ time facilities.

## Important APIs and Data Structures

- Types and traits: `timespec64`
- Functions/operators/helpers: `gettimeofdayMonotonic`, `asm`, `dividend`

## Control Flow

The inline routine issues the z/Architecture `stcke` instruction, checks the condition code, subtracts the Unix epoch offset, shifts from TOD-clock units, divides into seconds and nanoseconds, and writes the result into the output `timespec64`. Failure to read the clock returns `-1`; success returns `0`.

## Dependencies

Direct includes are `<time.h>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SUPPORT_IBM_GETTOD_ZOS_H`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by libc++ platform support on z/OS, especially chrono, locale, and thread sleep facilities that expect POSIX-like names even when the system C library lacks them.

## Risks

Platform assumptions are the main risk: z/OS availability, ABI types such as `timespec64`, and exact semantics of `sleep`, `usleep`, locale categories, or assembler constraints must stay aligned with IBM system headers.

## Test and Build Signals

Build signals are z/OS-target libc++ header builds and platform tests for chrono time, sleeps, and locale creation/destruction. Runtime signals include valid negative-input handling, interruption/remainder behavior, and locale APIs linking on `__MVS__`.
