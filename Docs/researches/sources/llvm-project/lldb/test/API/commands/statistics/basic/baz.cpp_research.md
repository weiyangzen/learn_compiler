# Research: sources/llvm-project/lldb/test/API/commands/statistics/basic/baz.cpp

## Purpose
Split-DWARF helper translation unit that defines `Baz` and `baz` so statistics tests can force type and DWO loading.

## Important APIs/Data Structures
C/C++ symbols and data structures: baz, Baz.

## Control Flow
The inferior program is compiled by the adjacent LLDB API test; breakpoints, watchpoints, source-info queries, or trace sessions rely on its stable functions, globals, comments, and line numbers.

## Dependencies
No nonlocal dependency is declared in this file beyond the LLDB test harness context..

## Integration Points
Built or referenced by nearby Python tests in LLDB statistics command tests; source comments and symbol names form a contract with the test scripts.

## Risks
- Line-number-sensitive comments and symbol names can break tests if moved or renamed without updating the Python expectations.

## Test and Build Signals
- Build succeeds for the adjacent LLDB API test and debugger commands stop at expected symbols/lines.
- C++ compilation is part of the signal.
