# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/unimplemented/CMakeLists.txt

## Purpose
This CMake file builds a fallback `clangdRemoteIndex` library for configurations compiled without remote index support.

## Important APIs/Data Structures
It adds an include directory pointing back to clangd sources and creates `clangdRemoteIndex` from `UnimplementedClient.cpp`, linking `clangdSupport` and depending on `ClangDriverOptions`.

## Control Flow
When the parent remote CMake file takes the `CLANGD_ENABLE_REMOTE` false branch, this subdirectory supplies a library with the same public client factory symbol as the real implementation.

## Dependencies
The target depends only on clangd support/logging and enough include path setup to include `index/remote/Client.h`.

## Integration Points
Consumers such as `dexp` can link `clangdRemoteIndex` regardless of remote build configuration. At runtime the factory logs an error and returns null.

## Risks
The fallback must stay ABI/API-compatible with `Client.h`. The extra include directory is broad and relative; moving this file or source layout can break header resolution.

## Test/Build Signals
A remote-disabled build should link all consumers of `clangdRemoteIndex`. Runtime smoke tests should verify `remote::getClient` returns `nullptr` and logs the intended diagnostic.
