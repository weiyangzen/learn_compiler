# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/utils/Exceptions.py

## Purpose
shared Dexter utility module. Module documentation begins: Provides Dexter-specific exception types..

## Important APIs/Data Structures
- class Dexception extends Exception at line 10; key methods: no methods.
- class Error extends Dexception at line 16; key methods: no methods.
- class DebuggerException extends Dexception at line 22; key methods: __init__, __str__.
- class LoadDebuggerException extends DebuggerException at line 34; key methods: no methods.
- class NotYetLoadedDebuggerException extends LoadDebuggerException at line 40; key methods: __init__.
- class CommandParseError extends Dexception at line 49; key methods: __init__.
- class NonFloatValueInCommand extends CommandParseError at line 61; key methods: __init__.
- class ToolArgumentError extends Dexception at line 70; key methods: no methods.
- class BuildScriptException extends Dexception at line 76; key methods: __init__.
- class HeuristicException extends Dexception at line 84; key methods: no methods.

## Control Flow
- Import-time class definitions establish the object model; runtime behavior enters through instantiated methods rather than top-level execution.
- Notable call sites include: __init__, str, pop, super.

## Dependencies
- no Python imports in the file

## Integration Points
- Integrates with debugger controller abstractions that produce DextIR program state.

## Risks
- Main risk is API drift with neighboring Dexter modules because this file is small but imported by package-level code.

## Test/Build Signals
- Exercised indirectly by Dexter feature tests and lit-driven debugger runs in this subset.
