# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/visualstudio/VisualStudio.py

## Purpose
Visual Studio debugger adapter or COM bridge. Module documentation begins: Interface for communicating with the Visual Studio debugger via DTE..

## Important APIs/Data Structures
- class DbgEvent extends IntEnum at line 44; key methods: no methods.
- class VisualStudio extends DebuggerBase at line 62; key methods: __init__, _create_solution, _load_solution, _custom_init, _custom_exit, _project_file, _dte_version, _location.
- function _load_com_module() at line 25.
- module-level data/constants: VSBreakpoint.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Top-level helper functions provide reusable operations called by tools, adapters, or tests.
- Notable call sites include: namedtuple, load_module, defaultdict, __init__, Create, _load_com_module, DTE, clear, _add_conditional_breakpoint, VSBreakpoint.

## Dependencies
- imports abc
- imports os
- imports sys
- imports enum (IntEnum)
- imports pathlib (PurePath, Path)
- imports collections (defaultdict, namedtuple)
- imports typing (List)
- imports dex.command.CommandBase (StepExpectInfo)
- imports dex.debugger.DebuggerBase (DebuggerBase, watch_is_active)
- imports dex.dextIR (FrameIR, LocIR, StepIR, StopReason, ValueIR)
- imports dex.dextIR (StackFrame, SourceLocation, ProgramState)
- imports dex.utils.Exceptions (Error, LoadDebuggerException)
- Plus 2 additional entries of the same kind.

## Integration Points
- Connects to Dexter package modules: dex.command.CommandBase, dex.debugger.DebuggerBase, dex.dextIR, dex.utils.Exceptions, dex.utils.Imports, dex.utils.ReturnCode.
- Integrates with debugger controller abstractions that produce DextIR program state.

## Risks
- Windows/Visual Studio COM automation is platform- and installation-sensitive.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
