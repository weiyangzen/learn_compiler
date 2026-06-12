# Research: sources/llvm-project/lldb/test/API/debuginfod/SplitDWARF/main.c

## Purpose
`sources/llvm-project/lldb/test/API/debuginfod/SplitDWARF/main.c` is a native C/C++ fixture for LLDB debuginfod symbol and executable lookup. It provides deterministic code locations, variables, and side effects for adjacent LLDB API tests.

## Important APIs/Data Structures
- Functions: func, main.

## Control Flow
- Execution starts in `main`, performs the fixture-specific calls or mutations, then returns a simple status for the debugger-driven test.
- Helper functions create named breakpoint/watchpoint locations or repeated call paths that the Python test can target.

## Dependencies
- Uses only language/runtime basics with no explicit include dependencies in this file.
- Compiled as C by the adjacent Makefile when listed as `C_SOURCES`.

## Integration Points
- The adjacent Python API test relies on this fixture for source line markers, symbol names, variable addresses, and process output.

## Risks
- Risk is mainly accidental loss of symbols, line locations, or side effects consumed by the paired test.

## Test and Build Signals
- Build signal is successful compilation through the local Makefile or default test harness rules.
- Runtime signal is the paired LLDB test reaching the expected function, line, variable value, stop reason, or process output.
