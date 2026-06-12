# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/RestartRequestHandler.cpp

## Purpose
Handles DAP `restart` for sessions originally launched by lldb-dap.

## Important APIs/data structures
Uses optional `RestartArguments`, stored `last_launch_request`, `restarting_process_id`, `thread_ids`, `SBProcess`, and shared `LaunchProcess`.

## Control flow
Rejects missing processes and attach restarts. If new launch arguments are provided, updates the stored launch request and configuration. Kills the old process if needed, clears old thread IDs, relaunches, sends a process event, then either sends an entry stopped event or continues immediately.

## Dependencies
Depends on `DAP`, `DAPError`, `EventHelper`, `LLDBUtils`, protocol requests, request framework, and LLDB process APIs.

## Integration points
Shares launch logic with launch handling and process-exit filtering in `EventHelper` through `restarting_process_id`.

## Risks
Restart does not run pre-run commands according to FIXME comments. Incorrect old PID handling could terminate the session when the killed process exits.

## Test/build signals
Tests should cover restart after launch, rejecting attach restart, new launch arguments, stop-at-entry, process kill failures, and ignoring old process exit events.
