# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/NameSearchContext.cpp

## Purpose
This file implements helper methods for `NameSearchContext`, the object LLDB uses during Clang-backed name lookup to synthesize or collect Clang declarations for variables, functions, and types discovered outside the current AST.

## Important APIs/data structures
The key methods are `AddVarDecl`, `AddFunDecl`, `AddGenericFunDecl`, `AddTypeDecl`, `AddLookupResult`, and `AddNamedDecl`. They use LLDB `CompilerType`, `TypeSystemClang`, `ClangUtil::GetQualType`, and Clang AST nodes including `VarDecl`, `FunctionDecl`, `ParmVarDecl`, `TypedefNameDecl`, `TagDecl`, `ObjCInterfaceDecl`, `LinkageSpecDecl`, and `FunctionProtoType`. `m_function_types` prevents duplicate function declarations with the same `CompilerType`.

## Control flow
`AddVarDecl` validates the input type, gets the owning `TypeSystemClang`, creates a static `VarDecl` in `m_decl_context`, stores it in `m_decls`, and returns it. `AddFunDecl` validates type and duplicate status, optionally wraps the target context in an `extern "C"` linkage spec, creates an extern `FunctionDecl`, synthesizes parameter declarations from `FunctionProtoType`, rejects overloaded operators with invalid parameter counts, stores the declaration, and returns it. `AddGenericFunDecl` builds a variadic function type returning `UnknownAnyTy` and delegates to `AddFunDecl` with `extern_c=true`.

`AddTypeDecl` inspects a Clang `QualType` and adds the underlying typedef declaration, tag definition/self declaration, or Objective-C interface declaration. `AddLookupResult` appends every declaration from an existing Clang lookup result, and `AddNamedDecl` appends a single provided declaration.

## Dependencies
The file depends on `NameSearchContext.h`, `ClangUtil.h`, LLDB expression logging through `lldb/Utility/LLDBLog.h`, Clang AST declaration/type APIs, LLVM containers, and LLDB's Clang type-system bridge.

## Integration points
These helpers are used by LLDB's Clang AST source/name-lookup path when an expression references symbols, functions, namespaces, or types found in debug info or runtime symbol tables. The output vector `m_decls` becomes the set of declarations Clang can consider during semantic analysis of an expression.

## Risks
The `extern_c` path creates a `LinkageSpecDecl` but carries a FIXME noting that it should be added to `m_decl_context`; this may affect AST ownership or visibility assumptions. Function synthesis relies on the provided type being a `FunctionProtoType`; otherwise it logs but still may produce an incomplete function declaration. Operator overloads are guarded by parameter-count validation, but other semantic constraints may still be missed. Duplicate suppression is by `CompilerType`, which may not represent every semantically distinct overload scenario.

## Test/build signals
Relevant tests should cover variable declaration synthesis, duplicate function type suppression, extern "C" declarations, variadic generic functions, typedef/tag/ObjC type declarations, and operator overload rejection. Build signals include compatibility with current Clang `FunctionDecl::Create` and `ParmVarDecl::Create` signatures.
