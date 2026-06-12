# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/server/CMakeLists.txt

## Purpose
This CMake file defines the `clangd-index-server` executable that serves a Dex-backed clangd index over gRPC.

## Important APIs/Data Structures
It sets LLVM `Support`, creates `clangd-index-server` from `Server.cpp`, depends on remote index proto/service targets, disables PCH reuse, and links `clangDaemon`, `clangdSupport`, monitoring/index/service proto libraries, `clangdRemoteMarshalling`, and `${REFLECTION_LIBRARY}`.

## Control Flow
CMake ensures generated protobuf and gRPC sources exist, builds the server executable, and links all runtime pieces needed for loading local indexes, marshalling protobuf messages, serving monitoring requests, and optionally enabling gRPC reflection.

## Dependencies
The target depends on generated proto targets, clangd daemon/support libraries, remote marshalling, and optional reflection support supplied by the larger build configuration.

## Integration Points
This target is added only in remote-enabled builds. It pairs with `Client.cpp` and `Monitor.cpp` through shared proto services and `Marshalling.cpp`.

## Risks
Build failures can arise if generated proto targets are missing or reflection library variables are inconsistent. The server has direct runtime dependency on Dex index loading through `clangDaemon`.

## Test/Build Signals
A remote-enabled build should compile and link `clangd-index-server`. Smoke tests should start it with an index file and absolute project root, then query it with `dexp remote:` and `clangd-index-server-monitor`.
