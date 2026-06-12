# Research: sources/llvm-project/lldb/include/lldb/Expression/LLVMUserExpression.h

## Purpose
Defines the LLVM-backed specialization of `UserExpression`, adding access to early and late LLVM pass managers used during expression lowering.

## Important APIs/Data Structures
`LLVMUserExpression`, `IRPasses`, `GetExecutionUnit`, `GetIRPasses`, and LLVM RTTI hooks. `IRPasses` carries pointers to legacy function and module pass managers.

## Control Flow
A language-specific LLVM expression subclass parses the user text, may install early/late pass managers, and eventually produces an `IRExecutionUnit`. Consumers query `GetExecutionUnit` and `GetIRPasses` through this abstract interface.

## Dependencies
Includes LLVM legacy pass-manager support and `UserExpression`; uses maps, strings, and vectors for derived implementations.

## Integration Points
Bridges generic user-expression control flow with LLVM IR optimization/transformation stages before interpretation or JIT execution.

## Risks
The pass-manager pointers are non-owning and can be null, so implementations must guard their lifetimes. The API is abstract; derived classes must preserve `UserExpression` execution semantics while adding LLVM-specific state.

## Test/Build Signals
Build coverage comes from LLVM expression implementations. Tests should verify pass installation ordering, null pass handling, and that derived expressions expose the correct execution unit after parse.
