# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/server/RPCServerSourceEmitter.cpp

## Purpose
This file emits generated server-side RPC method implementations that decode arguments, call LLDB SB APIs, encode return values, and support selected callbacks.

## Important APIs/Data Structures
Important data includes `MethodsWithPointerReturnTypes`. Key methods include `EmitMethod`, `EmitStorageForParameters`, `EmitDecodeForParameters`, `CreateMethodCall`, `CreateEncodeLine`, `EmitEncodesForMutableParameters`, `EmitMethodCallAndEncode`, and `EmitCallbackFunction`.

## Control Flow
For each `Method`, the emitter optionally emits a callback trampoline, writes a `HandleRPCCall` function, declares storage, decodes incoming packets, calls the actual SB method or constructor, encodes the return value, then encodes mutable out parameters. Pointer, SB class, string, array, void baton, and function pointer cases each have custom handling.

## Dependencies
It depends on Clang AST types, `RPCCommon`, LLVM streams/strings, and generated/runtime RPC types such as `RPCStream`, `RPCValueDecoder`, `RPCServerObjectDecoder`, `Bytes`, `CallbackInfo`, and `Connection`.

## Integration Points
`lldb-rpc-gen.cpp` feeds it supported SB API methods. The generated `.cpp` files include `RPCUserServer.h`, generated `SBAPI.h`, and lldb-rpc common headers.

## Risks
Pointer-return support is limited to a hard-coded size map. Callback support assumes a function pointer plus `void *` baton pattern. Mutable parameter encoding and pointer-plus-length heuristics must match SB API semantics.

## Test/Build Signals
Signals are generated server source compilation, RPC shell tests for pointer/callback cases, and runtime RPC calls that round-trip return values and mutable parameters.
