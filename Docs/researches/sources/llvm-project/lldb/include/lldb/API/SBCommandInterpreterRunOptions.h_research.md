# Research: sources/llvm-project/lldb/include/lldb/API/SBCommandInterpreterRunOptions.h

## Purpose
This header defines option and result wrappers for running LLDB's command interpreter loop. It controls stop/echo/printing/history/event/thread behavior and reports error counts.

## Important APIs and Data Structures
`SBCommandInterpreterRunOptions` exposes getters/setters for stop on continue/error/crash, echo commands/comments, print results/errors, add to history, auto-handle events, spawn thread, and allow repeats. `SBCommandInterpreterRunResult` exposes `GetNumberOfErrors`. Both wrap private `CommandInterpreterRunOptions`/`CommandInterpreterRunResult` through unique pointers.

## Control Flow
Clients configure an options object and pass it to `SBDebugger::RunCommandInterpreter` or `SBCommandInterpreter` flows. LLDB consumes the private options and returns or fills a result object with execution diagnostics.

## Dependencies
The header includes `<memory>` and `SBDefines.h`, and forward-declares private command interpreter option/result classes.

## Integration Points
It is used by `SBDebugger` and `SBCommandInterpreter` command-loop APIs. It separates interactive-loop policy from the debugger object itself.

## Risks
Some options override or interact with parameters on `RunCommandInterpreter`, so precedence must remain documented and tested. Defaults affect interactive behavior and automated clients.

## Test/Build Signals
Tests should verify default option values, each setter/getter, run-loop behavior under stop conditions, and result error counts. Header compile and SWIG binding compatibility are build signals.
