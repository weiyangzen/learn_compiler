# Research: sources/llvm-project/libc/test/src/__support/RPC/CMakeLists.txt

## Purpose
This CMake file creates the RPC support test target and registers the RPC smoke test.

## Important APIs/Data Structures
It defines custom target `libc-rpc-tests` and uses `add_libc_test` to add `rpc_smoke_test` with dependency `libc.src.__support.RPC.rpc`.

## Control Flow
The file unconditionally creates the custom target and unconditionally adds the smoke test.

## Dependencies
It depends on libc's RPC support target and CMake test infrastructure.

## Integration Points
This file connects low-level RPC support to the build's test graph.

## Risks
There is no target gating in this file, so unsupported RPC configurations must be handled by the dependency target or outer build configuration.

## Test/Build Signals
Successful configuration creates `libc-rpc-tests` and includes `rpc_smoke_test`.
