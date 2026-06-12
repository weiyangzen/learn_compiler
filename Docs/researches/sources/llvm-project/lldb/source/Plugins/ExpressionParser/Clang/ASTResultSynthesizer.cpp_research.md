# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ASTResultSynthesizer.cpp

## Purpose
`ASTResultSynthesizer.cpp` implements a Clang `SemaConsumer` that rewrites LLDB expression ASTs so the final expression statement is captured in a synthetic result variable. It also records persistent declarations and persistent dollar-prefixed types for later registration in the target scratch AST.

## Important APIs and Data Structures
Key methods are `TransformTopLevelDecl()`, `HandleTopLevelDecl()`, `SynthesizeFunctionResult()`, `SynthesizeObjCMethodResult()`, `SynthesizeBodyResult()`, `RecordPersistentTypes()`, `RecordPersistentDecl()`, and `CommitPersistentDecls()`. It uses Clang `FunctionDecl`, `ObjCMethodDecl`, `CompoundStmt`, `VarDecl`, `Sema`, `ASTContext`, and LLDB `ClangPersistentVariables`.

## Control flow
Top-level handling walks declarations, recursing through `LinkageSpecDecl`. In non-top-level mode it finds `$__lldb_expr` or `$__lldb_expr:` bodies, records persistent types, and rewrites the last non-null statement if it is a non-void expression. Lvalue results become a static pointer initialized with the expression address when addressable; rvalues become a static result variable initialized with the expression. After successful parsing, persistent declarations are deported into the scratch AST and registered.

## Dependencies
The implementation depends on Clang AST/Sema APIs, `ClangASTImporter`, `ClangPersistentVariables`, `TypeSystemClang`, `Target`, LLDB logging/assert utilities, and LLVM casting/printing helpers.

## Integration points
This consumer sits in the Clang expression parser pipeline ahead of code generation. Its synthetic variables are consumed by later IR transforms and materialization/dematerialization code. Persistent decl registration integrates with target language state and the scratch type system.

## Risks
The rewrite depends on Clang AST invariants and `Sema` availability. Address-taking for lvalues can fail for const integral/static member cases, so the code explicitly falls back to rvalue capture. Function/objective-C body absence during completion must be tolerated. Incorrect result synthesis can break expression result `$0` handling or IR generation.

## Test/build signals
Signals include expression tests for lvalue/rvalue results, void expressions, Objective-C expressions, persistent variables/types, top-level code, static const member access, and verbose expression AST logging.
