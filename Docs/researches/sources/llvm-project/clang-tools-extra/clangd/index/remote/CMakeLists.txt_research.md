# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/CMakeLists.txt

## Purpose
This CMake file controls whether clangd remote index support is built as a real gRPC/protobuf stack or as a no-op compatibility library.

## Important APIs/Data Structures
When `CLANGD_ENABLE_REMOTE` is true, it generates protobuf libraries for `Index.proto`, `MonitoringService.proto`, and `Service.proto`, defines `GOOGLE_PROTOBUF_NO_RTTI=1`, builds `clangdRemoteIndex` from `Client.cpp`, and adds `marshalling`, `server`, and `monitor` subdirectories. Otherwise it adds the `unimplemented` subdirectory.

## Control Flow
The remote-enabled branch builds proto targets, wires proto target dependencies needed for linking, includes the generated binary directory, builds the static client library, links it with proto/marshalling/daemon/support libraries, then descends into support tools. The disabled branch still produces a `clangdRemoteIndex` library with the same public symbol shape.

## Dependencies
Dependencies include the local proto-generation CMake functions, gRPC/protobuf-generated targets, `clangDaemon`, `clangdSupport`, and `clangBasic`.

## Integration Points
This file determines what `index/remote/Client.h::getClient` resolves to for all downstream users, including `dexp` and remote-mode clangd integrations.

## Risks
The global `add_definitions(-DGOOGLE_PROTOBUF_NO_RTTI=1)` is noted as a FIXME and can affect more than the intended target. Generated proto targets are coupled by both filename and target-name dependencies. Remote-disabled builds must keep the unimplemented library ABI compatible with the real client.

## Test/Build Signals
Configure and build with `CLANGD_ENABLE_REMOTE` both on and off. Remote-on should produce client, server, monitor, marshalling, and proto targets; remote-off should still link consumers of `clangdRemoteIndex`.
