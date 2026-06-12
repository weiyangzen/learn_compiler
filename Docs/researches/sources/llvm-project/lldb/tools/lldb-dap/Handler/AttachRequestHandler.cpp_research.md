# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/AttachRequestHandler.cpp

## Purpose
Handles DAP `attach` by initializing LLDB state and attaching to an existing process, core file, remote target, or transferred session target.

## Important APIs/data structures
Uses `AttachRequestArguments`, optional `DAPSession`, `SBAttachInfo`, `SBTarget`, `SBListener`, configuration fields, and DAP command hooks.

## Control flow
Initializes or reuses a debugger, sets attach configuration, runs init/source-map/pre-run commands, creates or finds the target, performs attach/core/remote/custom attach command flow under synchronous mode, waits for a stopped process, runs post-run commands, and defers the final response until `configurationDone`.

## Dependencies
Depends on `DAP`, `EventHelper`, `LLDBUtils`, protocol requests, LLVM filesystem/path support, and LLDB attach/listener APIs.

## Integration points
Feeds `DAP::SetTarget`, `DAP::RunAttachCommands`, target handoff sessions, and later `ConfigurationDoneRequestHandler`.

## Risks
Attach commands can leave the debugger selected target/process in unexpected states. Core-file sessions are marked non-live and stop-at-entry. `debuggerRoot` changes process cwd.

## Test/build signals
Tests should cover attach by PID/name, wait-for launch, core files, gdb-remote, custom attach commands, session attach, failed target IDs, and timeout waiting for stop.
