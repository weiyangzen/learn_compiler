# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/framework/CMakeLists.txt

## Purpose
Builds the shared framework library used inside `ClangdXPC.framework`.

## Important APIs/data structures
Uses CMake `set(SOURCES)`, `add_clang_library(... SHARED)`, and `create_clangd_xpc_framework`.

## Control flow
Defines `ClangdXPCLib` from `ClangdXPC.cpp`, declares a dependency on `clangd`, then invokes the framework macro to package it as `ClangdXPC`.

## Dependencies
Depends on `ClangdXPC.cpp`, the `clangd` executable target, and the framework macro included by the parent XPC CMake file.

## Integration points
Connects the minimal framework library shim to the full macOS framework bundle assembly.

## Risks
The target naming relationship between `ClangdXPCLib` and `ClangdXPC` must match the framework macro's expectations.

## Test/build signals
Successful build of `ClangdXPCLib` and `ClangdXPC` validates this file.
