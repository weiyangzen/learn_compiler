# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/DisconnectRequestHandler.cpp

## Purpose
Handles DAP `disconnect`.

## Important APIs/data structures
Uses optional `DisconnectArguments`, DAP `is_attach`, and `DAP::Disconnect`.

## Control flow
Defaults `terminateDebuggee` to true for launch sessions and false for attach sessions, overrides it when the request provides a value, then delegates session cleanup to `DAP::Disconnect`.

## Dependencies
Depends on `DAP`, protocol requests, request framework, LLVM errors, and standard optional.

## Integration points
Triggers target/process cleanup, event handler shutdown, command hooks, and transport loop termination through `DAP`.

## Risks
Incorrect attach/launch state can terminate or preserve the debuggee contrary to user expectation.

## Test/build signals
Tests should cover launched disconnect, attached disconnect, explicit `terminateDebuggee` true/false, and cleanup idempotency.
