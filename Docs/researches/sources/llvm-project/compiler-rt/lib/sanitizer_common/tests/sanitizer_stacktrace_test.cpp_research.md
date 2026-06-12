# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_stacktrace_test.cpp

## Purpose
This test validates stack unwinding and stack trace printing primitives in sanitizer_common.

## Important APIs/Data Structures
It uses `BufferedStackTrace`, `StackTrace`, `FastUnwindTest`, frame-pointer arrays, `GetCurrentPc`, `PrintTo`, and the platform hook `BufferedStackTrace::UnwindImpl`. GoogleMock regex matchers validate printed traces.

## Control Flow
The fixture builds synthetic frame-pointer chains and stack bounds, then tests fast unwind basics, loops, misaligned frame pointers, zero/one-frame limits, below-previous-frame cases, and low-address frames. Printing tests verify full traces, truncation, empty traces, returned lengths, zero-size buffers, and null-buffer death behavior. Separate tests cover slow unwind and current PC capture.

## Dependencies
The file depends on sanitizer stacktrace/common/internal headers, GoogleTest, GoogleMock, STL strings/algorithms, and platform macros that skip some tests on SPARC.

## Integration Points
Stack unwinding is used for reports, allocation stack capture, stack depot, and thread history across sanitizer runtimes.

## Risks
Synthetic frame-pointer tests are architecture-sensitive. The file also defines `BufferedStackTrace::UnwindImpl` for the unit-test environment, so linkage assumptions matter.

## Test/Build Signals
Passing indicates fast unwinder boundary checks, printed stack formatting contracts, and current-PC helpers behave as expected for the test platform.
