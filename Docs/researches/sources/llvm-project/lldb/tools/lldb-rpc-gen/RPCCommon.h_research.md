# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/RPCCommon.h

## Purpose
This header declares the shared data model and helper API for LLDB RPC code generation.

## Important APIs/Data Structures
Important declarations are `Param`, `GenerationKind`, `Method`, and `FileEmitter`. It also declares type predicates, mangling helpers, namespace conversion helpers, SB class policy helpers, and constructor default-argument support.

## Control Flow
Emitter and visitor code include this header, construct `Method` objects from Clang declarations, and use helper predicates to decide how to emit server/library code.

## Dependencies
It depends on Clang AST/ASTContext/CXX declarations and LLVM `ToolOutputFile`/raw streams.

## Integration Points
The server header/source emitters derive from or consume these declarations, and `lldb-rpc-gen.cpp` uses them while traversing SB headers.

## Risks
The header uses `using namespace clang` globally, which simplifies generator code but can leak names to includers. `FileEmitter` owns output state and indentation; misuse can produce malformed generated files.

## Test/Build Signals
Signals are successful generator compilation and generated files with valid signatures, indentation, and includes.
