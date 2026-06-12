# Research: sources/llvm-project/lldb/tools/lldb-dap/EventHelper.cpp

## Purpose
Translates LLDB events into DAP events and runs the shared event thread.

## Important APIs/data structures
Implements process, stopped, continued, exited, invalidated, memory, module, breakpoint, thread, diagnostic, and capability events. Uses `LaunchMethod`, DAP thread/module state, breakpoint wrappers, and protocol event bodies.

## Control flow
`EventThread` waits on the debugger listener, classifies events, finds the owning `DAP` via `DAPSessionManager`, and dispatches to static handlers. Process state changes send stopped/continued/exited/terminated events; module and breakpoint changes send incremental client events.

## Dependencies
Depends on `DAP`, `DAPSessionManager`, protocol events/requests/types, JSON helpers, LLDB SB event APIs, breakpoint utilities, and LLVM formatting/thread naming.

## Integration points
Started by `DAPSessionManager::GetEventThreadForDebugger`; called by configuration, restart, launch/attach, memory, and variable update paths.

## Risks
Event-to-session routing can fail for invalid or newly handed-off targets. Thread and module mutex ordering is documented to prevent deadlock. Restart handling must not terminate the adapter on old process exits.

## Test/build signals
Tests should cover stopped reasons, stdout/stderr, module load/unload/change, breakpoint resolution events, invalidation support flags, diagnostics broadcast, and child target startDebugging reverse requests.
