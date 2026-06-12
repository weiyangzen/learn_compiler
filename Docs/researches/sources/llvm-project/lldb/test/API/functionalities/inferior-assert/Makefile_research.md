# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-assert/Makefile

## Purpose
Build recipe for the inferior-assert test executable.

## Important APIs and Data Structures
Sets `C_SOURCES := main.c` and includes shared `Makefile.rules`.

## Control Flow
The LLDB test harness invokes `self.build()`, this Makefile compiles `main.c`, and the resulting `a.out` is loaded by the Python test.
The build step is intentionally ordinary so the debugger behavior is dominated by the assertion stop, not by special link or compiler options.

## Dependencies
Depends on the LLDB test-suite make infrastructure and the listed `main.c`.

## Integration Points
Connects `TestInferiorAssert.py` to the crashing/asserting C program it debugs.
The shared rules also determine the output name and debug-info flags that the Python test assumes when it runs `file`, `run`, expression, and register commands.

## Risks
Changing source selection or build flags can move line tables and invalidate breakpoint/assert-location checks.

## Test and Build Signals
A successful build produces the executable used by the assertion tests.
