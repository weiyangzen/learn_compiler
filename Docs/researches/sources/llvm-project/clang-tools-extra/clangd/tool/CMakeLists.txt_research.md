# Research: sources/llvm-project/clang-tools-extra/clangd/tool/CMakeLists.txt

## Purpose

Defines CMake targets for the main `clangd` executable and supporting `clangdMain` library.

## Important APIs and Data Structures

`LLVM_OPTIONAL_SOURCES`, `add_clang_library(clangdMain STATIC ...)`, `add_clang_tool(clangd ...)`, `LLVM_LINK_COMPONENTS`, and optional XPC library variables are central.

## Control Flow

CMake builds shared main logic into `clangdMain`, links the `clangd` tool target, and conditionally includes platform-specific support such as XPC where enabled.

## Dependencies

Depends on LLVM/Clang CMake macros, clangd libraries, tool main source files, and platform feature variables.

## Integration Points

Integrates clangd into the clang-tools-extra build and install/test targets.

## Risks

Missing or stale library lists cause link errors when tool code gains dependencies; optional platform libraries need careful gating.

## Test and Build Signals

Signals are successful configuration and build of the `clangd` executable across supported platforms.
