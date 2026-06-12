# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/XPCTransport.cpp

## Purpose
Implements clangd's `Transport` over Apple's XPC service mechanism for JSON-RPC/LSP messages.

## Important APIs/data structures
Defines an internal `XPCTransport : Transport`, `encodeError`, `decodeError`, `xpcClosure::connection_handler`, globals for the active transport and handler, and public `newXPCTransport()`.

## Control flow
Outgoing `notify`, `call`, and `reply` build JSON-RPC objects and pass them to `sendMessage`, which converts JSON to XPC and sends on the current client connection. `loop` installs global closure state and enters `xpc_main`. The connection handler receives XPC dictionaries, converts them to JSON, validates JSON-RPC shape in `handleMessage`, and dispatches to `MessageHandler` callbacks.

## Dependencies
Depends on `Conversion.h`, clangd `Protocol.h`, `Transport.h`, `support/Logger.h`, LLVM error utilities, libdispatch/XPC APIs, and `LSPError`.

## Integration points
Provides the XPC transport factory consumed by clangd when running as an XPC service. It bridges clangd's transport abstraction with macOS XPC event delivery.

## Risks
The file uses process-global pointers to emulate C callbacks; only one active XPC transport is supported. `xpc_main` never returns, connection lifetime assumptions are explicit, and malformed messages are logged or can cancel the connection.

## Test/build signals
Build success requires macOS XPC support. Functional signals come from the XPC test client and JSON conversion unit tests; transport behavior is mostly integration-tested.
