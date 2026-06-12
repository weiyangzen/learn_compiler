# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/JSONTransportTestUtilities.h

## Purpose
This header provides an in-memory `JSONTransport` implementation and mock message handler for testing LLDB JSON transport protocols.

## Important APIs/Data Structures
`TestTransport<Proto>` derives from `lldb_private::transport::JSONTransport<Proto>` and implements `Send` overloads for `Evt`, `Req`, and `Resp`. `MockMessageHandler<Proto>` mocks `Received`, `OnError`, and `OnClosed`.

## Control Flow
`createPair` returns two independent transports sharing a `MainLoop`. Each `Send` asserts a handler exists, then schedules a pending callback that invokes the handler's typed `Received` method.

## Dependencies
The header depends on `FileSystem`, `JSONTransport`, `MainLoop`, `FileSpec`, LLVM raw streams and error matchers, GoogleMock, and GoogleTest.

## Integration Points
Protocol unit tests can use this transport to exercise message dispatch without real pipes or sockets.

## Risks
The pair returned by `createPair` is not cross-wired; each transport delivers to its own registered handler. Tests must understand that this helper models asynchronous delivery, not a real duplex connection.

## Test/Build Signals
Failures usually indicate unregistered handlers, callback scheduling issues, or protocol message-type mismatches.
