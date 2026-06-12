# Research: sources/llvm-project/lldb/tools/lldb-dap/DAPSessionManager.cpp

## Purpose
Implements the singleton manager for multiple concurrent DAP sessions and shared debugger event threads.

## Important APIs/data structures
`ManagedEventThread` owns a broadcaster and thread and stops/joins on destruction. `DAPSessionManager` tracks `m_active_sessions`, `m_debugger_event_threads`, and disconnect failure state.

## Control flow
Sessions register/unregister by `MainLoop *`. Shutdown calls `DisconnectAllSessions`, schedules loop termination callbacks, and waits until all sessions unregister. Event threads are reused per debugger ID through weak pointers; expired entries are removed.

## Dependencies
Depends on `DAP`, `EventHelper::EventThread`, LLDB debugger/listener/broadcaster APIs, `MainLoopBase`, LLVM threading/color diagnostics, and standard locks/condition variables.

## Integration points
`DAP::StartEventThread`, `DAP::StopEventHandlers`, target handoff, and event dispatch use this manager to find owning DAP sessions and share event listeners.

## Risks
Race handling is explicit: the stop listener is installed before creating the event thread. Locking around sessions and event-thread maps must avoid deadlocks during shutdown callbacks.

## Test/build signals
Tests should cover multi-session registration, shared debugger reuse, session handoff, disconnect-all failure propagation, and event-thread cleanup.
