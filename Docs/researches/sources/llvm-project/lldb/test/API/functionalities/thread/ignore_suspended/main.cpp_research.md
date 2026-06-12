# Research: sources/llvm-project/lldb/test/API/functionalities/thread/ignore_suspended/main.cpp

## Purpose
Test simulates situation when suspended thread could stop process // where thread that is a real reason of stop says process // should not stop in it's action handler. #include <chrono> #include <thread> void thread1() { // Will be suspende

## Important APIs/Data Structures
- Functions: `thread1`, `thread2`, `main`.

## Control Flow
- entry/function sequence includes `thread1`, `thread2`, `main`.
- creates or coordinates worker threads to expose debugger thread-state behavior
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `chrono`.
- Includes `thread`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- timing and scheduler behavior can change when debugger stops or resumes threads

## Test and Build Signals
- contains `breakpoint` marker/text
- contains `thread` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
