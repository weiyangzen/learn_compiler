# Research: sources/llvm-project/lldb/unittests/Process/gdb-remote/GDBRemoteTestUtils.h

## Purpose
This header defines shared fixtures and mock transports for gdb-remote unit tests.

## Important APIs/Data Structures
`GDBRemoteTest` is a GoogleTest fixture with static socket setup. `MockConnection` derives from `Connection`, mocks read/connect methods, reports connected state, and captures writes into a packet vector. `MockServer` derives from `GDBRemoteCommunicationServer`, disables ACKs, enables error strings, and exposes packet send/read and response helpers. `MockServerWithMockConnection` wires the server to `MockConnection` and exposes captured packets.

## Control Flow
Tests either use real socket pairs with `MockServer` or in-memory write capture through `MockServerWithMockConnection`. Packet helpers avoid locking and ACK negotiation to keep unit tests deterministic.

## Dependencies
Dependencies include `GDBRemoteCommunicationServer`, `lldb/Utility/Connection`, GoogleTest, and GoogleMock.

## Integration Points
The header is included by all gdb-remote unit tests in this group and abstracts the transport details needed to assert packet strings.

## Risks
The mocks implement only the subset of `Connection` used by these tests. Any product code path requiring real reads, URI details, or disconnect semantics may need expanded mock behavior.

## Test/Build Signals
Successful compilation and passing tests signal that the test-only transport still satisfies `GDBRemoteCommunicationServer` expectations.
