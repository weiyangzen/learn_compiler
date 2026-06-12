# Research: sources/llvm-project/lldb/tools/lldb-dap/DAP.h

## Purpose
Declares the main `DAP` session type and its shared state for a Debug Adapter Protocol connection backed by LLDB.

## Important APIs/data structures
Defines breakpoint maps, `OutputType`, broadcaster bits, `ReplMode`, `DAPTransport`, and the final `DAP` class implementing `DAPTransport::MessageHandler`. Important fields include `debugger`, `target`, `configuration`, `function_breakpoints`, `instruction_breakpoints`, `exception_breakpoints`, `thread_ids`, `modules`, `request_handlers`, reverse request handlers, and cancellation structures.

## Control flow
The header exposes lifecycle APIs for debugger initialization, event-thread startup, launch/attach configuration, request dispatch, output/progress/event sending, LLDB command execution, breakpoint installation, source mapping, source references, and transport callbacks.

## Dependencies
Includes protocol request/type definitions, LLDB SB interfaces, transport, variables, breakpoints, session manager, output redirector, progress events, and LLVM containers/threading primitives.

## Integration points
Every handler in this group receives a `DAP &`. Event dispatch, logging, source mapping, module tracking, and variable references all integrate through this object.

## Risks
The class is broad and mutable. Adding fields or APIs can introduce lock-order, lifetime, and stale-state bugs, especially with shared event threads and reused debugger sessions.

## Test/build signals
Compilation validates cross-header dependencies. Runtime coverage should exercise all major request paths because most DAP behavior flows through this interface.
