# Research: sources/llvm-project/lldb/include/lldb/Core/Debugger.h

## Purpose
Declares LLDB's central debugger object. A `Debugger` owns targets, platforms, command/script interpreters, IO streams/handlers, broadcasters/listeners, settings, plugin state, telemetry/diagnostics, progress/statusline state, and cooperative interruption bookkeeping.

## Important APIs/Data Structures
`Debugger` derives from `UserID` and `Properties`. Static APIs manage global lifecycle and lookup (`Initialize`, `Terminate`, `CreateInstance`, `Destroy`, `FindDebuggerWithID`, thread pool, diagnostics). Instance APIs cover IO files/streams, command and script interpreters, source manager, selected execution context, target/platform lists, IO handlers, logging, settings getters/setters, plugin loading, event forwarding/handling, REPL, interruption (`RequestInterrupt`, `InterruptRequested`, reports), diagnostics/progress, destroy callbacks, event handler thread control, process output flushing, source file cache, and safe auto-load paths. Debug builds add `TestingProperties`.

## Control Flow
Clients create a debugger instance, configure streams/settings, create or select targets, run command/IO/event loops, and receive/broadcast process, breakpoint, progress, and diagnostic events. Long-running operations cooperatively check interruption state and report interruption metadata.

## Dependencies
Depends on many core/host/target/utility headers: events, format entities, IO handlers, source/statusline/telemetry/settings, host threads/streams/terminal, execution contexts, platforms/targets, broadcasters, diagnostics, files, structured data, LLVM dynamic libraries, threading, string maps, and thread pools.

## Integration Points
This is the root integration point for command interpreter, target list, process event handling, breakpoint event handling, script interpreters, plugin loading, logging, diagnostics, progress, source caching, and public SB debugger objects.

## Risks
The class coordinates many threads and mutable subsystems, so teardown order, stream locking, event forwarding, and destroy callbacks are high-risk. Interrupt state is cooperative and must be checked by long-running operations. Settings changes can affect UI, source display, script behavior, and auto-loading security.

## Test/Build Signals
Debugger lifecycle tests, command interpreter tests, IO handler tests, event forwarding tests, breakpoint/process event tests, logging tests, plugin-loading tests, interruption tests, progress/statusline tests, and SBDebugger API tests exercise this header.
