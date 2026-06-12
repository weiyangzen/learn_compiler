# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangUtil.h

## Purpose

`ClangUtil.h` declares a compact utility namespace for manipulating Clang-backed LLDB compiler types and declarations.

## Important APIs and Data Structures

- `ClangUtil` is a static-method-only struct.
- Type helpers include `IsClangType`, `GetQualType`, `GetCanonicalQualType`, `RemoveFastQualifiers`, and `GetAsTagDecl`.
- Declaration helpers include `GetDecl` and `DumpDecl`.
- String helpers include `ToString(const clang::Type *)` and `ToString(const CompilerType &)`.

## Control flow

Callers use these helpers when they have LLDB `CompilerType`/`CompilerDecl` wrappers but need Clang-native `QualType`, `Decl`, or display strings.

## Dependencies

The header depends on Clang declaration/type headers and LLDB `CompilerType`.

## Integration points

The helpers are shared by Clang expression parser components, especially code that needs to log Clang types or compute details from compiler abstractions during IR rewriting.

## Risks

The API is intentionally thin and assumes callers understand when values are Clang-backed. Misuse with another type system can return null types or assert in `GetDecl`.

## Test/Build Signals

Signals include successful compilation against current Clang AST APIs, correct handling of invalid `CompilerType`, and stable type names in expression diagnostics/logs.
