# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/DAP.py

## Purpose
This file implements Dexter's abstract Debug Adapter Protocol debugger backend. It handles DAP process startup, JSON message framing, response/event state tracking, breakpoint synchronization, stepping, stack collection, and expression evaluation scaffolding.

## Important APIs/Data Structures
`Color` and `DAPMessageLogger` support optional DAP traffic logs. `DAPDebuggerCapabilities` stores adapter feature flags. `DAPDebuggerState` tracks initialized/launched/running/finished state, current thread, stop reason, stopped breakpoints, frame IDs, responses, breakpoint addresses, and capabilities. `DAP` extends `DebuggerBase` and defines request builders, breakpoint maps, launch/step/go methods, stack collection, and abstract adapter-specific hooks.

## Control Flow
`_custom_init()` starts the adapter subprocess, launches stdout/stderr reader threads, sends `initialize`, and waits for the response. The reader thread parses `Content-Length` framed JSON and `_handle_message()` updates shared state for events and responses. `launch()` sends `launch`, waits for initialization, flushes pending breakpoints, sends `configurationDone`, and waits for a process/thread. Stepping and continuing send DAP requests and wait for state transitions.

## Dependencies
It depends on `DebuggerBase`, `watch_is_active`, `dex.dextIR` classes, `DebuggerException`, `LoadDebuggerException`, `ReturnCode`, `Logger`, and `Timeout`, plus standard `json`, `subprocess`, `threading`, `time`, `shlex`, and filesystem modules.

## Integration Points
DAP subclasses provide `_debug_adapter_name`, `_debug_adapter_executable`, launch parameters, `version`, `frames_below_main`, and result parsing. Controllers use this class through the `DebuggerBase` interface. Conditional commands rely on its function and instruction breakpoint capability checks.

## Risks
The state object is written by the receiver thread while the main thread reads it, with limited locking. DAP adapters differ in event ordering and breakpoint ID semantics, so mappings and timeouts are delicate. `evaluate_expression` assumes a valid frame map from a recent stack trace.

## Test/Build Signals
Signals include successful adapter initialization, DAP message logs, breakpoint set responses, collected `StepIR` frames, and `ValueIR` evaluations. Failures surface as timeout errors, `DebuggerException`, or adapter stderr log entries.
