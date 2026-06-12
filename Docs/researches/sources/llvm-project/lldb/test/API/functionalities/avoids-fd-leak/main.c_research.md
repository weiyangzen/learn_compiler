# Research: sources/llvm-project/lldb/test/API/functionalities/avoids-fd-leak/main.c

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/avoids-fd-leak/main.c` is a native C/C++ fixture for LLDB file descriptor hygiene. It provides deterministic code locations, variables, and side effects for adjacent LLDB API tests.

## Important APIs/data structures
- Functions: main.
- Important globals/static data: int i, rv = 0;.
- Debugger marker comments/signals: int i, rv = 0; // Set breakpoint here..
- Observable string literals include: File descriptor %d is open.\n.

## Control Flow
- Execution starts in `main`, performs the fixture-specific calls or mutations, then returns a simple status for the debugger-driven test.

## Dependencies
- Includes: sys/types.h, sys/stat.h, unistd.h, errno.h, stdio.h.
- Compiled as C by the adjacent Makefile when listed as `C_SOURCES`.

## Integration Points
- The adjacent Python API test relies on this fixture for source line markers, symbol names, variable addresses, and process output.

## Risks
- Moving or rewriting marker lines can invalidate line-based breakpoints and test comments used by helpers.
- Renaming globals or changing storage duration can break watchpoint or expression expectations.

## test/build signals
- Build signal is successful compilation through the local Makefile or default test harness rules.
- Runtime signal is the paired LLDB test reaching the expected function, line, variable value, stop reason, or process output.
