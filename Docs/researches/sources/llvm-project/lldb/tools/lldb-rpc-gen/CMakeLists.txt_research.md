# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/CMakeLists.txt

## Purpose
This CMake file builds `lldb-rpc-gen`, the Clang-based generator for LLDB RPC server sources.

## Important APIs/Data Structures
The target sources are `RPCCommon.cpp`, server emitters, and `lldb-rpc-gen.cpp`. It links Clang AST/Basic/CodeGen/Frontend/Lex/Rewrite/Serialization/Tooling libraries and LLVM Support.

## Control Flow
CMake creates the generator executable and, unless already defined, stores its path in `LLDB_RPC_GEN_EXE` for downstream source-generation commands.

## Dependencies
Dependencies include Clang tooling/frontend libraries and LLVM Support.

## Integration Points
`lldb-rpc/LLDBRPCGeneration.cmake` consumes `LLDB_RPC_GEN_EXE` to generate RPC byproducts from SB API headers.

## Risks
Cross-compilation requires a host-runnable generator; the cache variable override is essential in that case. Clang API drift can break the tool.

## Test/Build Signals
Signals are successful `lldb-rpc-gen` build and downstream generation of RPC server files.
