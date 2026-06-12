# Research: sources/llvm-project/lldb/test/API/commands/trace/intelpt-trace/export_ctf_test_program.cpp

## Purpose
Inferior source fixture for LLDB trace tests in `intelpt-trace`, providing stable code locations or symbols for Intel PT decoding.

## Important APIs/Data Structures
C/C++ symbols and data structures: log_response, fast_handle_request, iterative_handle_request_by_id, main.

## Control Flow
The inferior program is compiled by the adjacent LLDB API test; breakpoints, watchpoints, source-info queries, or trace sessions rely on its stable functions, globals, comments, and line numbers.

## Dependencies
No nonlocal dependency is declared in this file beyond the LLDB test harness context..

## Integration Points
Built or referenced by nearby Python tests in LLDB Intel PT trace command tests; source comments and symbol names form a contract with the test scripts.

## Risks
- Line-number-sensitive comments and symbol names can break tests if moved or renamed without updating the Python expectations.
- Trace decoding depends on stable generated code, debug info, and CPU/Intel PT support.

## Test and Build Signals
- Build succeeds for the adjacent LLDB API test and debugger commands stop at expected symbols/lines.
- C++ compilation is part of the signal.
