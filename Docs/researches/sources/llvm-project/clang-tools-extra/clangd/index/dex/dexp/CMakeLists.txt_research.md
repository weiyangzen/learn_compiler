# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/dexp/CMakeLists.txt

## Purpose
This build file defines the `dexp` executable, an interactive Dex exploration tool for inspecting clangd indexes and remote index servers.

## Important APIs/Data Structures
The main CMake APIs are `set(LLVM_LINK_COMPONENTS LineEditor Support)`, `add_clang_executable(dexp Dexp.cpp DISABLE_PCH_REUSE)`, `clang_target_link_libraries`, and `target_link_libraries`. It links against `clangBasic`, `clangDaemon`, and `clangdRemoteIndex`.

## Control Flow
CMake declares the executable from `Dexp.cpp`, disables PCH reuse because gRPC adds pthread-related flags, adds required LLVM components, then links clang and clangd libraries needed for index loading, YAML output, line editing, and remote client support.

## Dependencies
Build dependencies include LLVM LineEditor and Support, clangBasic, clangDaemon, and the remote index library selected by the parent remote CMake configuration.

## Integration Points
The resulting `dexp` binary can load local index files through clangd serialization/Dex or connect to `remote:` addresses through `clangdRemoteIndex`. This file participates in the clang-tools-extra build graph below the Dex exploration directory.

## Risks
Because `dexp` links `clangdRemoteIndex`, availability and behavior depend on whether `CLANGD_ENABLE_REMOTE` built the real or unimplemented remote client. Disabling PCH reuse is required for compatibility with gRPC flags; removing it can create build failures in remote-enabled configurations.

## Test/Build Signals
The primary signal is that the `dexp` target configures and links in both remote-enabled and remote-disabled builds. Manual smoke tests include `dexp <index> -c "find query"` and `dexp remote:<addr> --project-root <root>`.
