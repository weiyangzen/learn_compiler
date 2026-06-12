# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/lldb/LLDB.py

## Purpose
LLDB debugger adapter for Dexter. Module documentation begins: Interface for communicating with the LLDB debugger via its python interface..

## Important APIs/Data Structures
- class LLDB extends DebuggerBase at line 25; key methods: __init__, __del__, _custom_init, _custom_exit, _translate_stop_reason, _load_interface, get_name, get_option_name.
- class LLDBDAP extends DAP at line 403; key methods: __init__, get_name, get_option_name, version, _debug_adapter_name, _debug_adapter_executable, frames_below_main, _post_step_hook.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Notable call sites include: __init__, Create, SetAsync, CreateTargetWithFileAndArch, getattr, DeleteAllBreakpoints, _add_conditional_breakpoint, BreakpointCreateByLocation, GetID, evaluate_expression.

## Dependencies
- imports os
- imports shlex
- imports subprocess (CalledProcessError, check_output, STDOUT)
- imports sys
- imports typing (List)
- imports dex.debugger.DebuggerBase (DebuggerBase, watch_is_active)
- imports dex.debugger.DAP (DAP)
- imports dex.dextIR (FrameIR, LocIR, StepIR, StopReason, ValueIR)
- imports dex.dextIR (StackFrame, SourceLocation, ProgramState)
- imports dex.utils.Exceptions (DebuggerException, LoadDebuggerException)
- imports dex.utils.ReturnCode (ReturnCode)
- imports dex.utils.Imports (load_module)

## Integration Points
- Connects to Dexter package modules: dex.debugger.DebuggerBase, dex.debugger.DAP, dex.dextIR, dex.utils.Exceptions, dex.utils.ReturnCode, dex.utils.Imports.
- Integrates with debugger controller abstractions that produce DextIR program state.

## Risks
- LLDB Python API availability and version differences can change adapter behavior.
- Process launching and timeout behavior depends on environment, quoting, and cleanup paths.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
