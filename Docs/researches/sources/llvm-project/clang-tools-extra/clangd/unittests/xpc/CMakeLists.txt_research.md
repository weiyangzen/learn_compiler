# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/xpc/CMakeLists.txt

## Purpose
Defines the clangd XPC unit-test target and its link dependencies.

## Important APIs/data structures
Uses CMake commands `set(LLVM_LINK_COMPONENTS)`, `add_custom_target`, `add_unittest`, and `target_link_libraries`.

## Control flow
CMake creates `ClangdXpcUnitTests`, adds the `ClangdXpcTests` executable from `ConversionTests.cpp`, then links it to XPC conversion, clangd daemon, LLVM support, and LLVM testing support libraries.

## Dependencies
Depends on `clangdXpcJsonConversions`, `clangDaemon`, `LLVMSupport`, and `LLVMTestingSupport`.

## Integration points
Integrates the XPC conversion tests into LLVM's unit-test build system under the clangd XPC feature area.

## Risks
Target availability depends on the surrounding XPC build guard and macOS-only XPC headers/libraries. Incorrect link libraries will surface as build failures.

## Test/build signals
Successful CMake generation and `ClangdXpcTests` build/run validate this file.
