# Research: sources/llvm-project/lldb/unittests/Host/JSONTransportTest.cpp

## Purpose
This file tests LLDB's JSON transport framework, including HTTP `Content-Length` delimited JSON, newline-delimited JSON-RPC transport, and typed request/response/event binding.

## Important APIs/Data Structures
The test defines a miniature `test_protocol` with `Request`, `Response`, `Event`, variant `Message`, JSON `toJSON/fromJSON` functions, `MyFnParams`, `MyFnResult`, and `ProtoDesc`. `JSONTransportTest<T>` uses `PipePairTest`, `MainLoop`, and a mock message handler. Concrete test transports subclass `HTTPDelimitedJSONTransport` and `JSONRPCTransport` to capture log messages. `TransportBinderTest` uses paired `TestTransport<ProtoDesc>` objects and `Binder<ProtoDesc>`.

## Control Flow
HTTP-delimited tests cover malformed headers, reading one message, reading multiple messages in one write, messages spanning read-buffer chunks, partial messages across loop runs, zero-byte writes, EOF, destroying transport during close callback, unhandled leftover data, invalid IO objects, and serialized writes. JSON-RPC tests mirror malformed input, reads, chunking, partial input, EOF, destroy-on-close, unhandled data, writes, and invalid IO. Binder tests cover outbound and inbound requests and events with normal parameters/results, void parameters, void results, captured callback arguments, response matching, and error/result callback dispatch.

## Dependencies
The file is disabled on Windows due to a referenced issue. It depends on `lldb/Host/JSONTransport.h`, JSON transport and pipe test utilities, FileSystem, NativeFile, MainLoop, LLVM JSON/error/format support, GoogleTest, and GoogleMock.

## Integration Points
JSON transport infrastructure is used by protocol-style LLDB components that exchange typed JSON messages over streams. The binder layer abstracts request/response/event dispatch on top of raw transport framing.

## Risks
The tests are asynchronous and depend on `MainLoop` callbacks, pipe behavior, EOF handling, and timeout callbacks. Exact serialization strings make output formatting changes visible. Windows is excluded, so platform parity is not validated here.

## Test/Build Signals
Passing tests indicate both framing implementations parse and write messages correctly, report malformed and incomplete data, handle EOF safely, tolerate transport destruction from close callbacks, reject invalid IO setup, and route typed binder calls/events to the right handlers.
