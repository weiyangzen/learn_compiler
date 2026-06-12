# Research: sources/llvm-project/lldb/unittests/DAP/Handler/ContinueTest.cpp

## Purpose
This request-handler test verifies that `ContinueRequestHandler` rejects continue requests when the selected target/process is not stopped. It protects the error path for invalid DAP `continue` requests.

## Important APIs/data structures
The test uses `ContinueRequestHandler`, `ContinueArguments`, `DAPTestBase`, `SBTarget`, and LLVM expected-error matchers. It sets `singleThread` and `threadId` fields for all-threads and single-thread cases.

## Control flow
The fixture installs an empty `SBTarget` as the selected target, constructs the handler, and runs it twice: once for all threads and once for one thread. Both results must fail with message `not stopped`.

## Dependencies
The file depends on `DAP.h`, `Handler/RequestHandler.h`, `Protocol/ProtocolRequests.h`, `TestBase.h`, LLDB SB API types, LLVM test error matchers, and gtest.

## Integration points
The handler bridges DAP protocol arguments to LLDB process control. This test specifically guards the precondition check before attempting `SBProcess::Continue` or thread-specific resume behavior.

## Risks
It only validates the non-stopped failure path. It does not cover stopped processes, successful continue responses, thread selection, process state transitions, or event emission after continue.

## Test/build signals
Passing tests signal that invalid continue requests fail deterministically with the expected diagnostic. Failures can indicate changed process-state validation or altered error text.
