# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/zeroth_frame/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/unwind/zeroth_frame`.

## Important APIs/Data Structures
- Functions: `func_inner`, `main`.
- Global/static data includes `int a = 1;  // Set breakpoint 1 here`.

## Control Flow
- entry/function sequence includes `func_inner`, `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- No explicit include dependencies are present in this file.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- source marker comments and expected line tables must remain aligned with the Python test

## Test and Build Signals
- contains `Set breakpoint` marker/text
- contains `breakpoint` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
