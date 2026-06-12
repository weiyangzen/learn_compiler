# Research: sources/llvm-project/lldb/tools/lldb-dap/DAP.cpp

## Purpose
Implements the central `DAP` session object for lldb-dap: message sending, LLDB debugger/target setup, source resolution, command hooks, cancellation, event-thread startup, process wait/disconnect, and request registration.

## Important APIs/data structures
Key methods include `Send`, `SendJSON`, `SendOutput`, `InitializeDebugger`, `SetConfiguration`, `SetTarget`, `Loop`, `Disconnect`, `WaitForProcessToStop`, and `SetSourceBreakpoints`. State is stored in breakpoint maps, `reference_storage`, source-reference tables, request-handler maps, reverse-response maps, cancellation sets, and module/thread bookkeeping.

## Control flow
Construction stores pre-init configuration and registers handlers. `Loop` and `TransportHandler` receive transport messages, enqueue them, and dispatch requests/responses/events. Launch/attach handlers initialize the debugger and target; event threads then translate LLDB events. Outgoing messages are sequence-numbered under `call_mutex`.

## Dependencies
Depends on LLDB SB APIs, `Protocol/*` DTOs, `Transport`, `JSONUtils`, `LLDBUtils`, request/response handlers, breakpoint wrappers, variables, and LLVM JSON/error/threading utilities.

## Integration points
It is the hub used by all request handlers, `EventHelper`, `DAPSessionManager`, output redirectors, and protocol transport.

## Risks
Concurrency is the main risk: active request tracking, cancellation, reverse requests, source references, modules, and event threads all require correct locking. Restart must ignore exit events from killed old processes.

## Test/build signals
Build signals are C++ API compatibility with LLDB/LLVM and protocol types. Behavioral tests should cover initialize/launch/attach, cancellation, restart, source references, output splitting, breakpoint replacement, and disconnect.
