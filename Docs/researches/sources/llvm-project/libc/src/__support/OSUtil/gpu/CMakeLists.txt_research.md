# Research: sources/llvm-project/libc/src/__support/OSUtil/gpu/CMakeLists.txt

## Purpose
Defines the GPU OS utility object library for exit and stderr support.

## Important APIs/Data Structures
The target `gpu_util` includes `exit.cpp`, `io.cpp`, and `io.h`.

## Control Flow
CMake creates the object library with RPC, string view, common, and memcpy dependencies.

## Dependencies
Dependencies include common support, `cpp::string_view`, RPC client, and inline memcpy.

## Integration Points
The parent OSUtil build aliases `gpu_util` for GPU targets.

## Risks
The implementation assumes RPC support is available between device and host/runtime.

## Test/Build Signals
GPU builds should verify RPC client linkage and object target creation.
