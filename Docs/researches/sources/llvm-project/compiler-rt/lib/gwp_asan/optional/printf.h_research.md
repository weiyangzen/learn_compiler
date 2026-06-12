# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/printf.h

## Purpose
This header defines the signal-safe print callback contract used by optional GWP-ASan reporting components.

## Important APIs/Data Structures
The only API is `gwp_asan::Printf_t`, a `void(const char *Format, ...)` function pointer supporting a restricted printf subset for integers, pointers, strings, and chars.

## Control Flow
There is no implementation flow in this header. Optional signal handlers call the callback while printing crash reports.

## Dependencies
The header has no includes and deliberately avoids libc types.

## Integration Points
`optional/segv_handler.h`, backtrace printers, options parser warnings, and test harness output capture all use `Printf_t`.

## Risks
Implementations must be signal-safe and must not allocate. Using a normal printf-like implementation inside a signal handler can introduce deadlocks or recursion.

## Test/Build Signals
`tests/platform_specific/printf_sanitizer_common.cpp` supplies a test implementation, and crash-report tests validate output paths.
