# Research: sources/llvm-project/lldb/source/API/SBCommandInterpreterRunOptions.cpp

## Purpose
`SBCommandInterpreterRunOptions.cpp` implements public run options and run results for the command interpreter loop.

## Important APIs/Data Structures
`SBCommandInterpreterRunOptions` owns a `CommandInterpreterRunOptions` in `m_opaque_up`. It exposes booleans for stop-on-continue, stop-on-error, stop-on-crash, echo commands/comments, print results/errors, add-to-history, auto-handle-events, spawn-thread, and allow-repeats. `SBCommandInterpreterRunResult` wraps `CommandInterpreterRunResult`.

## Control Flow
Options are simple getters/setters delegating to the private options object. Copy and assignment deep-copy the private state. Run result constructors copy private results, and accessors expose number of errors and final interpreter result enum.

## Dependencies
The file depends on `lldb/API/SBCommandInterpreterRunOptions.h`, `lldb/Interpreter/CommandInterpreter.h`, instrumentation, and standard `memory`.

## Integration Points
`SBDebugger::RunCommandInterpreter` and `SBCommandInterpreter::HandleCommandsFromFile` consume these options. The result wrapper reports loop termination state back to public API callers.

## Risks
Semantics are entirely delegated to private command interpreter code; this wrapper can silently expose new or changed defaults. Assignment assumes both objects own initialized private option/result state.

## Test/Build Signals
Tests should verify each setter/getter round trip, copy/assignment isolation, and result propagation from a real command-interpreter run with errors, quit requests, and crash-stop cases where available.
