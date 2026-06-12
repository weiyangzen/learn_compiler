# Research: sources/llvm-project/lldb/tools/lldb-rpc/CMakeLists.txt

## Purpose
This CMake file defines the umbrella `lldb-rpc` target and wires source/header generation for the LLDB RPC framework.

## Important APIs/Data Structures
It creates `add_custom_target(lldb-rpc ALL)`, configures code signing identity, adds the `lldb-rpc-gen` subdirectory, includes generation/header CMake modules, and adds dependencies on generated sources and headers.

## Control Flow
Configuration first ensures code-signing defaults, then builds/locates the generator, includes generation scripts, and makes the umbrella target depend on `lldb-rpc-generate-sources` and `liblldbrpc-headers`.

## Dependencies
Dependencies include the `lldb-rpc-gen` tool, `LLDBRPCGeneration.cmake`, `LLDBRPCHeaders.cmake`, and code-signing configuration variables.

## Integration Points
This is the entry point for producing generated RPC server sources and framework headers from LLDB SB APIs.

## Risks
Because the umbrella target is `ALL`, generation issues affect default builds. Cross-compilation depends on `LLDB_RPC_GEN_EXE` being host-runnable.

## Test/Build Signals
Signals are successful configure, generator build, `lldb-rpc-generate-sources`, `liblldbrpc-headers`, and the `lldb-rpc` umbrella target.
