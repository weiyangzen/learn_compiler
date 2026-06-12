# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/Conversion.cpp

## Purpose
Implements serialization between clangd/LLVM JSON values and XPC dictionary messages.

## Important APIs/data structures
Defines `jsonToXpc(const json::Value&)` and `xpcToJson(const xpc_object_t&)`. Uses XPC dictionaries, XPC strings, `llvm::to_string`, `json::parse`, and clangd logging.

## Control flow
`jsonToXpc` stringifies JSON and stores it under key `LSP` in a new XPC dictionary. `xpcToJson` checks for dictionary type, reads the `LSP` string, parses it as JSON, logs parse errors, and returns null JSON on failure.

## Dependencies
Depends on `xpc/Conversion.h`, `support/Logger.h`, LLVM JSON/string utilities, and `<xpc/xpc.h>`.

## Integration points
Used by `XPCTransport` for server communication and by `clangd-xpc-test-client` for sending/printing JSON-RPC messages.

## Risks
The conversion assumes the dictionary contains a valid `LSP` C string; missing keys or malformed payloads return null JSON. The caller owns/release-manages XPC objects.

## Test/build signals
Covered by `ConversionTests.cpp` round-trip tests and by XPC transport/client builds.
