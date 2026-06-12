# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/test-client/CMakeLists.txt

## Purpose
Defines the `clangd-xpc-test-client` tool target.

## Important APIs/data structures
Uses `add_clang_tool`, `set(LLVM_LINK_COMPONENTS)`, `clang_target_link_libraries`, and `target_link_libraries`.

## Control flow
CMake creates the test-client executable from `ClangdXPCTestClient.cpp`, depends on `ClangdXPC`, and links clang frontend/tooling libraries plus clangd daemon and XPC conversion support.

## Dependencies
Depends on `ClangdXPC`, `clangBasic`, `clangFormat`, `clangFrontend`, `clangSema`, `clangTooling`, `clangToolingCore`, `clangDaemon`, and `clangdXpcJsonConversions`.

## Integration points
Makes a developer/integration tool available for sending JSON-RPC lines to the clangd XPC service.

## Risks
The tool is macOS/XPC-specific and depends on framework packaging having completed before use.

## Test/build signals
Successful build of `clangd-xpc-test-client` and linkage against the framework/conversion libraries validate this configuration.
