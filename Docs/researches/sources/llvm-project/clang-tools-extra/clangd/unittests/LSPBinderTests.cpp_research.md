# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/LSPBinderTests.cpp

## Purpose
This file tests `LSPBinder`, the adapter that binds typed C++ handlers to raw JSON LSP calls, notifications, commands, and outgoing methods. It validates JSON encoding/decoding, callback plumbing, error propagation, and handler registration maps.

## Important APIs/Data Structures
- `LSPBinder::RawHandlers` stores raw method, notification, and command handlers.
- `LSPBinder::RawOutgoing` is mocked by `OutgoingRecorder`.
- `LSPBinder::OutgoingMethod<Params, Result>` wraps outgoing calls with typed params and typed replies.
- Local `Foo` is a JSON-serializable test type with `fromJSON()` and `toJSON()`.
- `capture()` stores callback results in an `std::optional<llvm::Expected<T>>`.
- `OutgoingRecorder::Received` records method-to-JSON-params traffic and echoes or fails calls.

## Control Flow
`IncomingCalls` binds member functions on a local `Handler` object, checks raw handler registration, invokes raw method handlers with valid and invalid JSON, verifies typed results and decode errors, exercises notifications and command handlers, and ensures no outgoing traffic was generated. `OutgoingCalls` creates typed outgoing methods, sends params through the raw outgoing recorder, verifies echoed typed replies, wrong-signature decode errors, and explicit outgoing failures.

## Dependencies
The test depends on `LSPBinder.h`, LLVM JSON/Error testing matchers, gtest/gmock, and `std::optional`.

## Integration Points
`LSPBinder` is used by LSP server/client glue where JSON payloads must be converted to protocol structs and back. The tests validate that clangd's LSP method tables and callback-style APIs can be exercised through raw transport-level handlers.

## Risks
- The local `Foo` type is intentionally minimal, so nested/optional protocol-field behavior is covered elsewhere.
- Invalid notification JSON is expected to be logged rather than surfaced to the test; this guards non-crashing behavior more than log content.
- Outgoing tests rely on JSON integer/string mismatch to prove reply decode failures.

## Test/Build Signals
Passing tests indicate typed incoming and outgoing LSP binding remains functional, handler maps contain the expected methods, and errors preserve useful diagnostic text.
