# Research: sources/llvm-project/lldb/include/lldb/Symbol/DeclVendor.h

## Purpose
Declares the abstract source of declarations and types not directly owned by a single compile unit.

## Important APIs/Data Structures
`DeclVendor` stores a `DeclVendorKind` and declares pure virtual `FindDecls`. It provides `GetKind`, virtual destruction, `FindTypes` convenience, and deletes copying.

## Control Flow
A concrete vendor receives a name lookup request, appends matching `CompilerDecl` values, and optionally limits matches. `FindTypes` builds on declarations to return `CompilerType` results.

## Dependencies
Depends on LLDB defines and vector storage; uses `ConstString`, `CompilerDecl`, and `CompilerType` through forward/private declarations.

## Integration Points
Integrated by expression/type lookup paths that need declarations from runtimes, scratch ASTs, modules, or external sources.

## Risks
Lookup semantics vary by vendor. The `append` and `max_matches` contract must be honored to avoid duplicate or excessive results. Returned declarations must remain valid in their owning type systems.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
