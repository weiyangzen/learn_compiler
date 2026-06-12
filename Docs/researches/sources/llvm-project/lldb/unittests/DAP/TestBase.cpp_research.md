# Research: sources/llvm-project/lldb/unittests/DAP/TestBase.cpp

## Purpose
This file implements the shared DAP unit-test harness declared in `TestBase.h`. It creates paired in-memory transports, a `DAP` instance, mock message handlers, debugger setup helpers, and YAML-backed core loading utilities.

## Important APIs/data structures
Key classes and functions are `TransportBase::SetUp`, `TransportBase::Run`, `DAPTestBase::SetUpTestSuite`, `TearDownTestSuite`, `CreateDebugger`, `LoadCore`, and `GetDebuggerSupportsTarget`. It uses `TestTransport<ProtocolDescriptor>`, `MockMessageHandler`, `MainLoop`, `Log`, `DAP`, `SBDebugger`, `SBTarget`, `SBProcess`, `TestFile`, `TempFile`, and LLDB `FileSystem`.

## Control flow
`TransportBase::SetUp` creates a transport pair, builds a `DAP` object on the server side, and registers handlers in both directions. `Run` posts a termination callback and runs the main loop to process queued messages. `DAPTestBase` initializes and terminates `SBDebugger` for the suite, configures debugger I/O through `/dev/null`, and materializes YAML input files into temporary binary/core files before loading the core into a target.

## Dependencies
The implementation depends on DAP core, logging, request/response handler headers, JSON transport test utilities, subsystem RAII, LLDB Host/FileSystem/MainLoop/Pipe APIs, LLDB SB APIs, LLVM filesystem/error utilities, gtest, and gmock.

## Integration points
Almost every DAP unit test that needs a live `DAP` instance or core-loaded process depends on this harness. It integrates protocol transport, event dispatch, mock expectations, LLDB debugger lifecycle, and test input materialization.

## Risks
Shared fixture behavior can mask or create failures across many tests. The harness assumes YAML input names, `/dev/null` availability, `SBDebugger` lifecycle correctness, and target support for the requested platform. `Run` terminates after one pending callback, so tests must enqueue expectations before dispatch.

## Test/build signals
When this file builds and works, DAP transport and debugger-backed tests can run consistently. Failures here typically cascade across many DAP tests as handler registration errors, main-loop failures, debugger initialization failures, or core-loading failures.
