# Research: sources/llvm-project/lldb/test/API/functionalities/thread/create_after_attach/main.cpp

## Purpose
Waiting to be released by the debugger. while (!g_thread_2_continuing) // Another thread will change this value { std::this_thread::sleep_for(microseconds(1)); } // Return return NULL; // Set third breakpoint here } void * thread_2_func (vo

## Important APIs/Data Structures
- Functions: `thread_1_func`, `thread_2_func`, `main`.
- Global/static data includes `volatile int g_thread_2_continuing = 0`; `int child_thread_continue = 0`; `int main_thread_continue = 0`.

## Control Flow
- entry/function sequence includes `thread_1_func`, `thread_2_func`, `main`.
- creates or coordinates worker threads to expose debugger thread-state behavior
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `attach.h`.
- Includes `chrono`.
- Includes `cstdio`.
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
