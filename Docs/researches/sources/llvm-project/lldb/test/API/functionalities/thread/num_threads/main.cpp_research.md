# Research: sources/llvm-project/lldb/test/API/functionalities/thread/num_threads/main.cpp

## Purpose
Fixture program for the LLDB API test scenario at `sources/llvm-project/lldb/test/API/functionalities/thread/num_threads`.

## Important APIs/Data Structures
- Functions: `thread3`, `thread2`, `thread1`, `main`.
- Global/static data includes `std::mutex mutex`; `std::condition_variable cond`; `pseudo_barrier_t thread3_barrier`; `int dummy = 47; // thread3-before-lock`; `std::vector<std::thread> thread_3s`.

## Control Flow
- entry/function sequence includes `thread3`, `thread2`, `thread1`, `main`.
- creates or coordinates worker threads to expose debugger thread-state behavior
- `main` provides the process lifetime and source locations used by the Python test

## Dependencies
- Includes `pseudo_barrier.h`.
- Includes `condition_variable`.
- Includes `mutex`.
- Includes `thread`.
- Includes `vector`.

## Integration Points
- Built by the same-directory Makefile/test harness when the associated Python LLDB API test calls `self.build()`.
- Source comments such as breakpoint markers and named functions are consumed indirectly by Python tests through file/line or symbol breakpoints.
- The inferior process behavior is designed to create debugger-visible stops, frames, variables, or diagnostics.

## Risks
- timing and scheduler behavior can change when debugger stops or resumes threads

## Test and Build Signals
- contains `thread` marker/text
- contains `line` marker/text
- Contains `main`, so it is a standalone inferior program fixture.
