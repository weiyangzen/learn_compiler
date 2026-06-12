# Research: sources/llvm-project/clang-tools-extra/clangd/xpc/CMakeLists.txt

## Purpose
Configures the clangd XPC subdirectory, including framework/test-client subdirectories and static libraries for JSON conversion and transport.

## Important APIs/data structures
Uses CMake variables `CLANGD_XPC_SOURCE_DIR`, `CLANGD_XPC_BINARY_DIR`, `CMAKE_MODULE_PATH`, `LLVM_OPTIONAL_SOURCES`, and `add_clang_library`.

## Control flow
The file adds custom CMake modules, includes the framework-creation macro, adds framework and test-client subdirectories, then defines `clangdXpcJsonConversions` and `clangdXpcTransport`.

## Dependencies
Depends on LLVM Support, `clangDaemon`, `clangdSupport`, `clangdXpcJsonConversions`, and `ClangDriverOptions` for the transport target.

## Integration points
This is the build-system entry point for the macOS-only XPC transport feature and packages subcomponents needed by clangd and its XPC framework.

## Risks
Build ordering is important because the framework macro and test client depend on `ClangdXPC`. Platform gating outside this file must prevent non-macOS builds from reaching XPC code.

## Test/build signals
CMake configure and target builds for `clangdXpcJsonConversions`, `clangdXpcTransport`, `ClangdXPC`, and `clangd-xpc-test-client` are the primary signals.
