# Research: sources/llvm-project/lldb/tools/lldb-rpc-gen/server/RPCServerHeaderEmitter.cpp

## Purpose
This file emits generated server-side RPC function class declarations.

## Important APIs/Data Structures
Important methods are `EmitMethod`, `EmitHandleRPCCall`, `EmitConstructor`, `EmitDestructor`, `GetHeaderGuard`, `Begin`, and `End` on `RPCServerHeaderEmitter`.

## Control Flow
The constructor calls `Begin` to emit header guard, include, and namespace. For each `Method`, `EmitMethod` emits a class named by the method's mangled name, deriving from `rpc_common::RPCFunctionInstance`. The destructor calls `End` to close the namespace and guard.

## Dependencies
It depends on `RPCCommon.h`, Clang AST headers, LLVM path/string/output utilities, and generated RPC common runtime headers.

## Integration Points
`lldb-rpc-gen.cpp` creates one emitter per SB header and feeds methods discovered by `SBVisitor`.

## Risks
Class names are mangled symbols; any invalid or unexpectedly long mangled name would affect generated C++ readability and possibly compiler limits. Header guards derive from output filenames.

## Test/Build Signals
Signals are generated `Server_*.h` files with balanced guards/namespaces and successful compilation against `RPCFunction.h`.
