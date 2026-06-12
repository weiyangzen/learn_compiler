# Research: sources/llvm-project/clang-tools-extra/clangd/support/CMakeLists.txt

## Purpose

Builds the `clangdSupport` static library containing shared utility code used across clangd.

## Important APIs and Data Structures

`add_clang_library(clangdSupport STATIC ...)`, `LLVM_LINK_COMPONENTS`, and optional atomic library variables define sources and link dependencies.

## Control Flow

CMake collects support source files such as context, cancellation, threading, tracing, markup, paths, token lexing, and filesystem wrappers into one library.

## Dependencies

Depends on LLVM and clang CMake infrastructure, platform threading/atomic checks, and the listed support sources.

## Integration Points

This is the integration hub for low-level clangd support utilities consumed by clangd core, tools, tests, and refactors.

## Risks

New support source files must be added here or downstream targets may fail to link. Platform-specific atomic/thread libraries are a portability risk.

## Test and Build Signals

Signals are successful CMake configuration and linking of targets that depend on `clangdSupport`.
