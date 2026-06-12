# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/auto_continue/main.c

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/auto_continue/main.c` is a native C/C++ fixture for LLDB breakpoint behavior. It provides deterministic code locations, variables, and side effects for adjacent LLDB API tests.

## Important APIs/data structures
- Functions: call_me, main.
- Important globals/static data: int change_me = 0;.
- Debugger marker comments/signals: printf("Set another breakpoint here.\n");; printf ("Set a breakpoint here: %d with: %d.\n", i, change_me);.
- Observable string literals include: Set another breakpoint here.\n; Set a breakpoint here: %d with: %d.\n.

## Control Flow
- Execution starts in `main`, performs the fixture-specific calls or mutations, then returns a simple status for the debugger-driven test.
- Helper functions create named breakpoint/watchpoint locations or repeated call paths that the Python test can target.

## Dependencies
- Includes: stdio.h.
- Compiled as C by the adjacent Makefile when listed as `C_SOURCES`.

## Integration Points
- The adjacent Python API test relies on this fixture for source line markers, symbol names, variable addresses, and process output.

## Risks
- Moving or rewriting marker lines can invalidate line-based breakpoints and test comments used by helpers.
- Renaming globals or changing storage duration can break watchpoint or expression expectations.

## test/build signals
- Build signal is successful compilation through the local Makefile or default test harness rules.
- Runtime signal is the paired LLDB test reaching the expected function, line, variable value, stop reason, or process output.
