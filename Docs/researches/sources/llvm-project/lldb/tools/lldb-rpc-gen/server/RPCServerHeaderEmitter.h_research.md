# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/server/RPCServerHeaderEmitter.h

## Purpose
This header declares the emitter that writes server-side RPC header files.

## Important APIs/Data Structures
The primary class is `lldb_rpc_gen::RPCServerHeaderEmitter`, derived from `FileEmitter`. Its public API is the constructor and `EmitMethod`; private helpers handle class boilerplate, header guards, and file begin/end.

## Control Flow
The emitter begins a file during construction, emits method class declarations on demand, and ends the file during destruction.

## Dependencies
It depends on `RPCCommon.h`, Clang AST declarations, and LLVM `ToolOutputFile`.

## Integration Points
`SBVisitor` in `lldb-rpc-gen.cpp` owns this emitter while visiting each input SB header.

## Risks
The destructor performs output emission, so object lifetime controls file finalization. Early returns or exceptions are not used here, but ownership still matters for complete generated headers.

## Test/Build Signals
Signals are generator output with the expected header guards, namespace, and `HandleRPCCall` declarations.
