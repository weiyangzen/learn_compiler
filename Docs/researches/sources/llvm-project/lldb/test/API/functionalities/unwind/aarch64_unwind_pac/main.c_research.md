# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/aarch64_unwind_pac/main.c

## Purpose
This program makes a multi tier nested function call to test AArch64 // Pointer Authentication feature. // To enable PAC return address signing compile with following clang arguments: // -march=armv8.3-a -mbranch-protection=pac-ret+leaf #in

## Important APIs/Data Structures
- Functions: `__attribute__`, `main`.

## Control Flow
- entry/function sequence includes `__attribute__`, `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `stdlib.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- signal delivery order may vary across operating systems

## Test and Build Signals
- contains `line` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
