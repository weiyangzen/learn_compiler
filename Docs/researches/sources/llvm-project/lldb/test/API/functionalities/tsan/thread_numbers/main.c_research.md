# Research: sources/llvm-project/lldb/test/API/functionalities/tsan/thread_numbers/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/tsan/thread_numbers`.

## Important APIs/Data Structures
- Functions: `main`.
- Global/static data includes `pthread_t t`; `pthread_t t1`; `pthread_t t`; `pthread_t t2`.

## Control Flow
- entry/function sequence includes `main`.
- creates or coordinates worker threads to expose debugger thread-state behavior
- allocates memory used by sanitizer/watchpoint assertions
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `pthread.h`.
- Includes `stdio.h`.
- Includes `stdlib.h`.
- Includes `unistd.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- timing and scheduler behavior can change when debugger stops or resumes threads
- requires sanitizer instrumentation and runtime support from the build toolchain

## Test and Build Signals
- contains `thread` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
