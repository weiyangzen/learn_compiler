# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/noreturn/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/unwind/noreturn`.

## Important APIs/Data Structures
- Functions: `func_c`, `func_b`, `func_a`, `main`.

## Control Flow
- entry/function sequence includes `func_c`, `func_b`, `func_a`, `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `stdio.h`.
- Includes `stdlib.h`.
- Includes `unistd.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- source marker comments and expected line tables must remain aligned with the Python test

## Test and Build Signals
- contains `line` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
