# Research: sources/llvm-project/lldb/test/API/api/multiple-debuggers/multi-process-driver.cpp

## Purpose
Test inferior/support source for the `multiple-debuggers` API test, creating the program state, functions, symbols, or headers that the Python test drives through LLDB.

## Important APIs/Data Structures
- Functions/methods include: `wait_for_stop_event, `walk_stack_to_main, `count_completed_threads, `count_successful_threads, `main`.
- Includes: <inttypes.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>, "lldb/API/LLDB.h", "lldb/API/SBCommandInterpreter.h", "lldb/API/SBCommandReturnObject.h", "lldb/API/SBDebugger.h", <chrono>.

## Control Flow
The fixture compiles into an inferior executable or helper source. The adjacent Python test sets breakpoints, evaluates expressions, inspects symbols, or launches this binary to exercise the target LLDB behavior.

## Dependencies
- Depends on the adjacent Makefile/test harness for compiler flags and on standard C/C++/Objective-C runtime facilities used in the file.
- Breakpoint comments and function names are part of the test contract with Python code.

## Integration Points
- Consumed by the adjacent API test directory, usually through `self.build()` and `lldbutil.run_to_source_breakpoint` or subprocess launch.
- Provides deterministic source locations, symbols, and runtime behavior for LLDB command/API assertions.

## Risks
- Optimizing compilers or unsupported architecture flags can remove expected frames, instructions, or symbols.
- Changing comments such as breakpoint markers can break Python test lookup.
- Undefined or platform-specific inline assembly/runtime behavior can make tests flaky outside intended targets.

## Test and Build Signals
- Build through the adjacent API test Makefile under dotest.
- Passing signal is that the Python test can set expected breakpoints and observe the intended values/symbols/output.
