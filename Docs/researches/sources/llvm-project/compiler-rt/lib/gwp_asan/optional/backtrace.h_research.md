# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/backtrace.h

## Purpose
This header declares optional backtrace provider hooks for GWP-ASan allocation tracking and signal-time crash reporting.

## Important APIs/Data Structures
It defines `PrintBacktrace_t` for human-readable trace printing, `SegvBacktrace_t` for signal-context unwinding, and getters for allocation, print, and SEGV backtrace functions.

## Control Flow
Callers obtain function pointers through `getBacktraceFunction()`, `getPrintBacktraceFunction()`, and `getSegvBacktraceFunction()`, then pass them into allocator options or the optional signal handler.

## Dependencies
It depends on `optional/printf.h` and `options.h` for callback types. Concrete implementations live in Fuchsia, libc, and sanitizer-common source files.

## Integration Points
`Options::Backtrace` can use the allocation backtrace callback. `tests/harness.h` installs print and SEGV backtrace callbacks into `segv_handler::installSignalHandlers`.

## Risks
The header notes that backtrace functions may allocate; allocator recursion guards must prevent GWP-ASan from servicing those allocations. Signal-context unwinders must be safe enough for fatal handler use.

## Test/Build Signals
Backtrace and crash-report tests validate that returned callbacks collect and print expected frames.
