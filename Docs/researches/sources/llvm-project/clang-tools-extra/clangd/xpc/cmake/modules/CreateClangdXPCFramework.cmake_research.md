# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/cmake/modules/CreateClangdXPCFramework.cmake

## Purpose
Defines the `create_clangd_xpc_framework` macro that assembles the `ClangdXPC.framework` bundle and embedded XPC service.

## Important APIs/data structures
Uses CMake `macro`, `configure_file`, `add_custom_command`, `add_custom_target`, `set_property`, symlink creation, and `llvm_codesign`.

## Control flow
The macro configures framework and service plist files, copies the framework library and `clangd` binary into the bundle layout, creates macOS framework symlinks, defines the `ClangdXPC` target, adds clean files, and code-signs both the service and framework.

## Dependencies
Depends on `CLANGD_XPC_SOURCE_DIR`, `CLANGD_XPC_BINARY_DIR`, plist templates, the framework library target, the `clangd` executable target, CMake file commands, and LLVM code-signing support.

## Integration points
Called from the XPC framework CMake file to package clangd as a valid macOS XPC framework with an embedded service.

## Risks
Bundle layout, symlink names, plist paths, and signing behavior are macOS-specific and brittle. Missing templates or target files will fail at build time.

## Test/build signals
Successful `ClangdXPC` target build and codesign operations are the primary signals.
