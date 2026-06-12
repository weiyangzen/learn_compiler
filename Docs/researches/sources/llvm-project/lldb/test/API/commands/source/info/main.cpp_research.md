# Research: sources/llvm-project/lldb/test/API/commands/source/info/main.cpp

## Purpose
Fixture for `source info`, defining `foo`, declaring `bar`, and embedding inline expectations for file, column, line, and function-name source lookup.

## Important APIs/Data Structures
C/C++ symbols and data structures: foo, main.
- LLDB command anchors: `source info`, `source info -f main.cpp -c 10`, `source info -f main.cpp -c 1`, `source info -f main.cpp -l 10`.

## Control Flow
The inferior program is compiled by the adjacent LLDB API test; breakpoints, watchpoints, source-info queries, or trace sessions rely on its stable functions, globals, comments, and line numbers.

## Dependencies
No nonlocal dependency is declared in this file beyond the LLDB test harness context..

## Integration Points
Built or referenced by nearby Python tests in LLDB source info command tests; source comments and symbol names form a contract with the test scripts.

## Risks
- Line-number-sensitive comments and symbol names can break tests if moved or renamed without updating the Python expectations.

## Test and Build Signals
- Build succeeds for the adjacent LLDB API test and debugger commands stop at expected symbols/lines.
- C++ compilation is part of the signal.
