# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/Conversion.h

## Purpose
Declares XPC/JSON conversion functions for clangd's XPC transport.

## Important APIs/data structures
Declares `xpc_object_t jsonToXpc(const llvm::json::Value &JSON)` and `llvm::json::Value xpcToJson(const xpc_object_t &XPCObject)`.

## Control flow
This header has no runtime control flow; it exposes conversion entry points implemented in `Conversion.cpp`.

## Dependencies
Depends on `llvm/Support/JSON.h` and Apple's `<xpc/xpc.h>`.

## Integration points
Included by XPC transport, XPC unit tests, and the test client.

## Risks
Including this header requires XPC headers, so it is platform-sensitive. Ownership expectations for `xpc_object_t` are implicit in callers.

## Test/build signals
Successful compilation of XPC conversion users validates declarations and platform availability.
