# Research: sources/llvm-project/lldb/test/API/functionalities/always-run-threads/main.cpp

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/always-run-threads/main.cpp` is a native C/C++ fixture for LLDB always-run thread scheduling behavior. It provides deterministic code locations, variables, and side effects for adjacent LLDB API tests.

## Important APIs/data structures
- Functions: set_thread_name, helper_thread_func, step_over_me, main.
- Important globals/static data: volatile int g_helper_count = 0;; volatile bool g_stop = false;; volatile bool g_sync_with_helper = false;; std::atomic<bool> g_ready{false};; int count_at_entry = g_helper_count;.
- Debugger marker comments/signals: int val = step_over_me(); // break here.
- Observable string literals include: %s; always-run.

## Control Flow
- Execution starts in `main`, performs the fixture-specific calls or mutations, then returns a simple status for the debugger-driven test.
- Helper functions create named breakpoint/watchpoint locations or repeated call paths that the Python test can target.
- Thread setup/synchronization is part of the runtime path, so debugger stop/resume behavior is observable across threads.

## Dependencies
- Includes: atomic, pthread.h, thread.
- Compiled as C++ by the adjacent Makefile when listed as `CXX_SOURCES`.

## Integration Points
- The adjacent Python API test relies on this fixture for source line markers, symbol names, variable addresses, and process output.

## Risks
- Moving or rewriting marker lines can invalidate line-based breakpoints and test comments used by helpers.
- Renaming globals or changing storage duration can break watchpoint or expression expectations.
- Thread timing and synchronization must stay deterministic enough for debugger stepping tests.

## test/build signals
- Build signal is successful compilation through the local Makefile or default test harness rules.
- Runtime signal is the paired LLDB test reaching the expected function, line, variable value, stop reason, or process output.
