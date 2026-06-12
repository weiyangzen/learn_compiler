# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTStructExtractor.cpp

## Purpose
`ASTStructExtractor.cpp` implements a Clang `SemaConsumer` that finds a wrapper function's embedded argument structure and records its layout in a `ClangFunctionCaller`. This lets LLDB rely on Clang's layout computation for function-call argument packets.

## Important APIs and Data Structures
Key methods are `ExtractFromFunctionDecl()`, `ExtractFromTopLevelDecl()`, `HandleTopLevelDecl()`, and the passthrough consumer/Sema methods. Important data structures are Clang `FunctionDecl`, `CompoundStmt`, `DeclStmt`, `RecordDecl`, `ASTRecordLayout`, and `ClangFunctionCaller` layout fields such as structure size, return offset/size, member offsets, and validity flag.

## Control flow
Top-level handling recurses through `LinkageSpecDecl`, finds the wrapper function by `m_wrapper_function_name`, then scans its compound body for a `DeclStmt` containing a `RecordDecl` with the requested structure name. Once found, it asks `ASTContext` for the record layout, copies structure size, return field offset/size, and every field offset into the function caller, and marks the structure valid.

## Dependencies
The implementation depends on `ClangFunctionCaller`, Clang AST/Sema/layout APIs, LLVM casting and raw streams, and LLDB logging support.

## Integration points
`ClangFunctionCaller` uses this consumer in its wrapper compilation path to learn how to materialize argument and return-value storage for an inferior function call.

## Risks
The extractor assumes the structure declaration appears directly as a declaration statement in the wrapper function body and that the return value is the final field. Changes to wrapper code shape can make extraction silently fail, leaving `m_struct_valid` false.

## Test/build signals
Signals include expression/function-call tests that require wrapper argument structs, correct return-value extraction offsets, and successful handling of linkage-spec-wrapped functions.
