# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/RequestHandler.cpp

## Purpose
Implements shared request-handler behavior: cancellation checks, LLDB API locking, launch mechanics, welcome/introduction output, instruction granularity parsing, and error response construction.

## Important APIs/data structures
Key helpers are `BaseRequestHandler::Run`, `LaunchProcess`, `PrintWelcomeMessage`, `PrintIntroductionMessage`, `HasInstructionGranularity`, `BuildErrorResponse`, `SendError`, `SendSuccess`, and `Send`.

## Control flow
`Run` rejects already cancelled requests, locks the LLDB API mutex, then invokes the derived handler. `LaunchProcess` builds `SBLaunchInfo`, handles `runInTerminal` via reverse requests and FIFO communication, runs launch commands or `SBTarget::Launch`, and waits for the process to stop.

## Dependencies
Depends on `DAP`, protocol request/response types, `RunInTerminal`, `LLDBUtils`, `JSONUtils`, `EventHelper`, LLDB launch/environment APIs, and LLVM errors/JSON.

## Integration points
All concrete handlers inherit from this framework. Launch and restart share `LaunchProcess`; response errors are normalized for the transport.

## Risks
The LLDB API mutex serializes handlers but can amplify deadlocks if handlers call into code with incompatible locks. `runInTerminal` depends on client capability and external FIFO handshakes.

## Test/build signals
Tests should cover parse failures, cancellation, interrupted responses, DAPError/NotStoppedError mapping, launch variants, stdio redirection, and run-in-terminal failure modes.
