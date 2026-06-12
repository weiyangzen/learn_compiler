# Research: sources/llvm-project/lldb/test/API/commands/thread/backtrace/main.cpp

## Purpose
Two-thread recursive C++ fixture that creates deep stacks and stops both threads at a shared breakpoint for backtrace repeat testing.

## Important APIs/Data Structures
C/C++ symbols and data structures: stop_here, recurse_a_bit_1, recurse_a_bit_2, main.

## Control Flow
The inferior program is compiled by the adjacent LLDB API test; breakpoints, watchpoints, source-info queries, or trace sessions rely on its stable functions, globals, comments, and line numbers.

## Dependencies
pseudo_barrier.h, thread.

## Integration Points
Built or referenced by nearby Python tests in LLDB thread backtrace command tests; source comments and symbol names form a contract with the test scripts.

## Risks
- Line-number-sensitive comments and symbol names can break tests if moved or renamed without updating the Python expectations.
- Thread scheduling can make stop ordering and hit counts platform-sensitive.
- Trace decoding depends on stable generated code, debug info, and CPU/Intel PT support.

## Test and Build Signals
- Build succeeds for the adjacent LLDB API test and debugger commands stop at expected symbols/lines.
- C++ compilation is part of the signal.
- Thread support is required for the build/run.
