# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ConfigurationDoneRequestHandler.cpp

## Purpose
Handles DAP `configurationDone`, completing launch/attach setup after breakpoints and initial configuration are sent.

## Important APIs/data structures
Uses `ConfigurationDoneArguments`, DAP `configuration_done`, `initial_thread_list`, deferred `on_configuration_done`, and LLDB process state.

## Control flow
Marks configuration complete, validates the process is stopped, sends target/custom capabilities, prints introduction text, snapshots initial threads, sends process event, then either sends an entry stopped event or continues the process. `PostRun` sends the delayed launch/attach response.

## Dependencies
Depends on `DAP`, `EventHelper`, `LLDBUtils`, protocol utilities/requests, and LLDB debugger/process APIs.

## Integration points
Completes the delayed response contract established by launch/attach handlers and triggers the first process/stopped/continued events.

## Risks
Command scripts that resume the process before configuration completes cause an error because breakpoints may have been missed.

## Test/build signals
Tests should cover stop-at-entry, non-stop unexpected state, delayed response ordering, initial threads baseline, and capability updates after target creation.
