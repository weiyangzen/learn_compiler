# Research: sources/llvm-project/clang-tools-extra/clangd/index/remote/monitor/CMakeLists.txt

## Purpose
This CMake file defines the `clangd-index-server-monitor` executable, a CLI for querying remote index server monitoring data.

## Important APIs/Data Structures
It sets LLVM `Support`, uses `add_clang_executable(clangd-index-server-monitor Monitor.cpp ...)`, depends on `clangdRemoteIndexServiceProto`, disables PCH reuse, and links `clangBasic`, `clangdSupport`, `clangdMonitoringServiceProto`, and `clangdRemoteIndexServiceProto`.

## Control Flow
CMake creates the executable from `Monitor.cpp`, ensures generated gRPC/protobuf headers are available, and links the support libraries needed to call the monitor service and format diagnostics.

## Dependencies
The target depends on generated monitoring and service protobuf/gRPC targets, clang basic support, and clangd support utilities.

## Integration Points
It is added from the remote-enabled parent directory and pairs with the monitor service registered by `clangd-index-server`.

## Risks
Because this target exists only in remote-enabled builds, users in remote-disabled builds cannot rely on the monitoring CLI. Proto target naming changes can break dependency or link declarations.

## Test/Build Signals
Remote-enabled build configuration should produce the executable. A smoke test can run it against a live server and verify JSON output fields such as uptime and index age.
