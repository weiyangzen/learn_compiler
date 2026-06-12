# Research: sources/llvm-project/lldb/test/API/commands/settings/use_source_cache/main.cpp

## Purpose
Provides a deliberately large C++ source file for LLDB source-cache testing; the size encourages LLVM MemoryBuffer to use mmap while the `calc` symbol gives tests a stable breakpoint target.

## Important APIs/Data Structures
C/C++ symbols and data structures: main, calc.

## Control Flow
The inferior program is compiled by the adjacent LLDB API test; breakpoints, watchpoints, source-info queries, or trace sessions rely on its stable functions, globals, comments, and line numbers.

## Dependencies
stdio.h.

## Integration Points
Built or referenced by nearby Python tests in LLDB source-cache setting tests; source comments and symbol names form a contract with the test scripts.

## Risks
- Line-number-sensitive comments and symbol names can break tests if moved or renamed without updating the Python expectations.

## Test and Build Signals
- Build succeeds for the adjacent LLDB API test and debugger commands stop at expected symbols/lines.
- C++ compilation is part of the signal.
