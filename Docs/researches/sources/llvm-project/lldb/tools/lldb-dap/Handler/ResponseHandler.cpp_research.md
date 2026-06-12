# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ResponseHandler.cpp

## Purpose
Implements handlers for responses to reverse DAP requests sent from lldb-dap to the client.

## Important APIs/data structures
`UnknownResponseHandler` prints unexpected responses to `llvm::errs`. `LogFailureResponseHandler` only prints when the reverse request response is an error.

## Control flow
When `DAP::Received(Response)` resolves an inflight reverse request, it calls the stored response handler with either a JSON body or error. These implementations consume and report failures.

## Dependencies
Uses LLVM JSON `Expected`, errors, string refs, and raw stderr stream.

## Integration points
Used by `DAP::SendReverseRequest`, run-in-terminal, and child-target `startDebugging` reverse requests.

## Risks
Diagnostics go to stderr rather than the DAP log. Unexpected successful non-string values in `UnknownResponseHandler` are not deeply printed.

## Test/build signals
Tests should verify reverse request errors are consumed and reported and that unknown response paths do not crash.
