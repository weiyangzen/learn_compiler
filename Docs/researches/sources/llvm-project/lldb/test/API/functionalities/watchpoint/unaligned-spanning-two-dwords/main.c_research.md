# Research: sources/llvm-project/lldb/test/API/functionalities/watchpoint/unaligned-spanning-two-dwords/main.c

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/watchpoint/unaligned-spanning-two-dwords`.

## Important APIs/Data Structures
- Functions: `main`.
- Global/static data includes `uint8_t bytebuf[16]`; `uint16_t shortbuf[8]`; `uint64_t dwordbuf[2]`.

## Control Flow
- entry/function sequence includes `main`.
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `stdint.h`.
- Includes `stdio.h`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- hardware watchpoint size/alignment support is platform-dependent

## Test and Build Signals
- contains `break here` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
