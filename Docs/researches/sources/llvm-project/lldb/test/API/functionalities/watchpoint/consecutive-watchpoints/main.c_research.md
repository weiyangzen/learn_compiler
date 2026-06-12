# Research: sources/llvm-project/lldb/test/API/functionalities/watchpoint/consecutive-watchpoints/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/watchpoint/consecutive-watchpoints`.

## Important APIs/Data Structures
- Functions: `main`.
- Declared data types: `fields`.
- Global/static data includes `uint32_t field1`; `uint32_t field2; // offset +4`; `uint16_t field3; // offset +8`; `uint16_t field4; // offset +10`; `uint16_t field5; // offset +12`; `uint16_t field6; // offset +14`; `struct fields var = {0, 0, 0, 0, 0, 0}`.

## Control Flow
- entry/function sequence includes `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `stdint.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- hardware watchpoint size/alignment support is platform-dependent

## Test and Build Signals
- contains `break here` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
