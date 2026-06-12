# Research: sources/llvm-project/lldb/test/API/functionalities/thread_plan/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/thread_plan`.

## Important APIs/Data Structures
- Functions: `call_me`, `main`.

## Control Flow
- entry/function sequence includes `call_me`, `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `stdio.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- timing and scheduler behavior can change when debugger stops or resumes threads

## Test and Build Signals
- contains `breakpoint` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
