# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/test-client/ClangdXPCTestClient.cpp

## Purpose
Implements a small command-line client that loads `ClangdXPC.framework`, connects to the clangd XPC service, sends JSON-RPC messages from stdin, and prints XPC responses.

## Important APIs/data structures
Uses `dladdr`, `dlopen`, `dlsym`, `xpc_connection_create`, XPC event handlers, `MemoryBuffer::getSTDIN`, `line_iterator`, `json::parse`, `jsonToXpc`, and `xpcToJson`.

## Control flow
The client derives the framework path from its loaded image location, dynamically loads the framework, resolves `clangd_xpc_get_bundle_identifier`, creates/resumes an XPC connection, installs an event handler, reads nonblank/non-comment stdin lines as JSON, sends each to clangd, then enters `dispatch_main`.

## Dependencies
Depends on `xpc/Conversion.h`, LLVM support libraries, dynamic loader APIs, libdispatch/XPC, and the framework shim function.

## Integration points
Provides manual and lit-style integration coverage for the clangd XPC service and conversion layer.

## Risks
Framework path derivation is layout-sensitive. The code exits on XPC interruption/invalid events, assumes each input line is complete JSON, and never returns from `dispatch_main`.

## Test/build signals
Build success and successful request/response printing against a packaged `ClangdXPC.framework` are the main signals.
