# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/backtrace_sanitizer_common.cpp

## Purpose
This file implements optional GWP-ASan backtrace collection and printing using sanitizer_common stacktrace infrastructure.

## Important APIs/Data Structures
It overrides/defines `__sanitizer::BufferedStackTrace::UnwindImpl`, implements `BacktraceCommon`, `Backtrace`, `SegvBacktrace`, and `PrintBacktrace`, and exposes them through the backtrace getter APIs.

## Control Flow
Normal allocation backtraces use fast unwinding when there is no signal context. SEGV backtraces pass the context and force slower unwinding to preserve the fault PC. `getBacktraceFunction()` initializes sanitizer common flags before returning the callback. Printing wraps the trace in `__sanitizer::StackTrace`.

## Dependencies
It depends on sanitizer_common headers for flags, stack traces, common utilities, and on GWP-ASan optional backtrace/options headers.

## Integration Points
The CMake file builds it into `RTGwpAsanBacktraceSanitizerCommon`, and the GWP-ASan unit tests link this provider for symbol-rich crash output.

## Risks
The getter is documented as thread-compatible and should be synchronized with other sanitizer_common flag users. Incorrect fast/slow unwind selection can drop the actual signal fault frame.

## Test/Build Signals
Backtrace death tests look for helper function names in crash reports. Build success depends on sanitizer_common object availability.
