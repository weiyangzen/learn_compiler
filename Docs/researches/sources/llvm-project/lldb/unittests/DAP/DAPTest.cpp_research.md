# Research: sources/llvm-project/lldb/unittests/DAP/DAPTest.cpp

## Purpose
This small test verifies that a `lldb_dap::DAP` instance can send a protocol event over the test transport and that the mock client receives the event. It is a smoke test for outbound DAP message delivery.

## Important APIs/data structures
The file uses `DAP::Send`, `protocol::Event`, `TransportBase`, `IsEvent`, the mock `client`, and `Run` from the DAP test harness.

## Control flow
The fixture sends an event named `my-event` with no body. The test then installs an expectation that the client receives that event and runs the `MainLoop` once to dispatch pending transport work.

## Dependencies
The test depends on `DAP.h`, `Protocol/ProtocolBase.h`, `TestBase.h`, gtest, gmock, and `std::optional`.

## Integration points
This file ties protocol serialization, transport registration, `DAP::Send`, and the `MainLoop` dispatch path together. It is a simple signal that the test harness transport pair is viable for higher-level DAP tests.

## Risks
The test covers only outbound event messages without a body. It does not cover requests, responses, sequencing, error propagation, or inbound client-to-DAP dispatch.

## Test/build signals
Passing tests show that outbound event emission reaches the mock client. Failures point to transport registration, message serialization, `DAP::Send`, or event matcher regressions.
