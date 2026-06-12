# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/LaunchRequestHandler.cpp

## Purpose
Handles DAP `launch` by creating a debugger target, applying configuration, and starting the debuggee.

## Important APIs/data structures
Uses `LaunchRequestArguments`, `LaunchResponse`, DAP configuration, `last_launch_request`, `SBTarget`, and launch/pre-run/post-run command hooks.

## Control flow
Initializes debugger, sets launch configuration, stores the request for restart, prints welcome text, optionally changes cwd to `debuggerRoot`, runs init commands, configures source maps, creates/sets target, runs pre-run commands, invokes shared `LaunchProcess`, then runs post-run commands. The response is delayed until `configurationDone`.

## Dependencies
Depends on `DAP`, `EventHelper`, `LLDBUtils`, protocol requests, request framework, LLVM errors and filesystem support.

## Integration points
Shares launch mechanics with restart through `BaseRequestHandler::LaunchProcess` and with `ConfigurationDoneRequestHandler` through delayed response state.

## Risks
`debuggerRoot` changes the adapter process cwd. Launch commands may replace the selected target, and restart relies on `last_launch_request` staying accurate.

## Test/build signals
Tests should cover normal launch, launch commands, source maps, debuggerRoot, pre/post commands, delayed response ordering, launch failure, and restart reuse.
