# Research: sources/llvm-project/cmake/Modules/FindGRPC.cmake

## Purpose
This module finds gRPC and Protobuf for LLVM projects and defines a helper to generate C++ and optional gRPC service sources from `.proto` files. It prefers CMake package configs but can fall back to system programs and libraries.

## Important APIs/data structures
- Option: `ENABLE_GRPC_REFLECTION`.
- Variables: `GRPC_INSTALL_PATH`, `GRPC_CPP_PLUGIN`, `PROTOC`, `REFLECTION_LIBRARY`.
- Imported/alias targets: `protobuf`, `grpc++`, and optionally `grpc++_reflection`.
- Function: `generate_proto_sources(GeneratedSource ProtoFile [GRPC] [DEPENDS ...])`.

## Control flow
- Requires `Threads`, finds Protobuf config, preserves/restores `PACKAGE_VERSION` around gRPC config lookup, then either creates aliases to config targets or falls back to `find_program`/`find_library`.
- In fallback mode it requires `grpc_cpp_plugin` and `protoc` on `PATH` and creates imported global library targets.
- `generate_proto_sources` computes absolute proto paths, output `.pb.cc/.pb.h` files, optional `.grpc.pb.cc/.grpc.pb.h`, and an `add_custom_command` invoking `protoc`.
- For imported protos, it adds `OBJECT_DEPENDS` from generated sources to generated headers.

## Dependencies
- Depends on Threads, Protobuf, gRPC, `protoc`, `grpc_cpp_plugin`, and CMake package metadata or system libraries.
- Reflection support depends on `grpc++_reflection`.

## Integration points
- Projects including this module link against normalized `protobuf`/`grpc++` target names regardless of config vs fallback discovery.
- Generated headers live in `CMAKE_CURRENT_BINARY_DIR`, so consumers must add that include directory.

## Risks
- The fallback path always links dynamically and is documented as legacy for newer gRPC versions.
- `PACKAGE_VERSION` pollution from transitive packages is explicitly worked around; changes in package configs can reintroduce leakage.
- `generate_proto_sources` only returns generated source files, so callers must remember include paths and dependencies.

## Test/build signals
- Configure signal: status messages report selected Protobuf/gRPC versions or library paths.
- Build signal: proto custom commands produce expected `.pb.*` and `.grpc.pb.*` files before dependent objects compile.
