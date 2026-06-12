# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/marshalling/CMakeLists.txt

## Purpose
This build file defines the `clangdRemoteMarshalling` static library, which converts clangd native index types to and from remote protobuf messages.

## Important APIs/Data Structures
It uses `add_clang_library(clangdRemoteMarshalling STATIC Marshalling.cpp ...)`, links `clangdRemoteIndexProto`, `clangDaemon`, and `clangdSupport`, depends on `clangdRemoteIndexProto`, and disables PCH reuse.

## Control Flow
CMake declares the library from `Marshalling.cpp`, records its proto dependency so generated headers exist first, and links it into the remote index build graph for both client and server use.

## Dependencies
The target depends on generated protobuf classes from `Index.proto` and clangd support/index libraries. PCH reuse is disabled because gRPC/protobuf-related compile flags can conflict with common PCH assumptions.

## Integration Points
`clangdRemoteMarshalling` is linked by `clangdRemoteIndex` and `clangd-index-server`. It is only reached from the remote-enabled branch in the parent CMake file.

## Risks
If proto generation changes target names or include paths, this target fails to compile before client/server code does. Its public header includes generated `Index.pb.h`, so consumers must see generated include directories from the parent configuration.

## Test/Build Signals
The strongest signal is a remote-enabled build compiling `Marshalling.cpp` after proto generation and successfully linking both client and server targets.
