# Research: sources/llvm-project/lldb/tools/lldb-dap/FunctionBreakpoint.h

## Purpose
Declares the lldb-dap function breakpoint wrapper.

## Important APIs/data structures
`FunctionBreakpoint` inherits from `Breakpoint`, stores `m_function_name`, exposes `SetBreakpoint`, and provides `GetFunctionName`.

## Control flow
The wrapper is constructed from a protocol `FunctionBreakpoint` and later installed or used to update an existing stored breakpoint.

## Dependencies
Depends on `Breakpoint.h`, DAP forward declarations, and protocol breakpoint types.

## Integration points
Instances are created by the function-breakpoints request handler and stored in `DAP::function_breakpoints`.

## Risks
The map key is the raw function name, so duplicate names are treated as updates rather than separate breakpoints. This matches current handler behavior but limits duplicate same-name entries.

## Test/build signals
Build confirms inheritance and protocol type compatibility. Request tests should cover multiple functions and duplicate-name updates.
