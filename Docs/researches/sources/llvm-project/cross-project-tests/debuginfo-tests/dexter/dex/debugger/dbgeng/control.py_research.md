# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/control.py

## Purpose
This file wraps dbgeng's `IDebugControl7` interface for execution control, expression evaluation, stack traces, breakpoint creation, event waiting, and engine options.

## Important APIs/Data Structures
ctypes structures include `DEBUG_STACK_FRAME_EX`, `DEBUG_VALUE_U`, and `DEBUG_VALUE`. Enums include `DebugValueType`, `DebugStatus`, and `DebugSyntax`. `IDebugControl7Vtbl` defines many COM slots, with selected methods typed. `Control` exposes Python methods such as `GetExecutionStatus`, `SetExecutionStatus`, `WaitForEvent`, `AddBreakpoint2`, `GetStackTraceEx`, `Execute`, `SetExpressionSyntax`, and `Evaluate`.

## Control Flow
Wrapper methods call the COM vtable, pass ctypes buffers, and use `aborter` for HRESULT validation. `Evaluate` asks dbgeng to evaluate an expression, maps supported debug value kinds to Python values and simple type names, and returns `None` on selected evaluation failures.

## Dependencies
It depends on `ctypes`, `functools.partial`, local `utils`, and local `breakpoint` definitions.

## Integration Points
`client.Client` constructs this wrapper. `setup.py` uses it to configure the engine, run to `main`, set exception behavior, and step. `dbgeng.py` uses it for stepping and expression evaluation.

## Risks
The vtable is large and manually defined; incorrect ordering is high risk. `Evaluate` supports only a subset of value types and raises for unexpected types. Fixed stack-frame buffer size is 128.

## Test/Build Signals
Signals include successful wait/step cycles, stack trace retrieval, expression evaluation for primitive values, and breakpoint creation/removal on Windows.
