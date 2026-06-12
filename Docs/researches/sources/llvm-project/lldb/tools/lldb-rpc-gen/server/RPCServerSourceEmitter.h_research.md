# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/server/RPCServerSourceEmitter.h

## Purpose
This header declares the emitter responsible for generated server-side RPC source files.

## Important APIs/Data Structures
The primary class is `lldb_rpc_gen::RPCServerSourceEmitter`, derived from `FileEmitter`. It exposes `EmitMethod` and hides helpers for comments, function headers/bodies, storage, decoding, method calls, encoding, mutable parameters, and callbacks.

## Control Flow
Construction emits fixed includes and `using namespace` lines. Calls to `EmitMethod` append one generated implementation and any callback trampoline needed by that method.

## Dependencies
It depends on `RPCCommon.h`, Clang AST types, and LLVM output stream support.

## Integration Points
`lldb-rpc-gen.cpp` creates this emitter for each generated `Server_SB*.cpp` file.

## Risks
The include preamble is hard-coded; generated sources depend on those runtime headers remaining available and compatible. Private helper ordering encodes assumptions about generated function structure.

## Test/Build Signals
Signals are generated source files with expected includes and successful compilation/linking into the RPC server.
