# Research: sources/llvm-project/lldb/source/Symbol/CompilerDeclContext.cpp

## Purpose
`CompilerDeclContext.cpp` implements a language-neutral declaration-context wrapper. It lets LLDB query lexical or semantic contexts without exposing concrete AST node types.

## Important APIs/data structures
- `CompilerDeclContext` stores a `TypeSystem` pointer and an opaque declaration-context handle.
- `FindDeclByName()` returns `CompilerDecl` matches, with optional ignoring of using declarations.
- `GetName()`, `GetScopeQualifiedName()`, `IsClassMethod()`, `GetLanguage()`, `IsContainedInLookup()`, and `GetCompilerContext()` expose context metadata.
- Equality operators compare type-system identity plus opaque context identity.

## Control flow
Most methods check `IsValid()` and return empty or false defaults when invalid. Valid contexts delegate to matching `TypeSystem::DeclContext*` methods. `IsContainedInLookup()` includes a fast path when the argument is the same wrapper object, then delegates containment semantics to the type system.

## Dependencies
The file depends on `CompilerDecl`, `TypeSystem`, `CompilerContext`, `ConstString`, and LLDB language enums. Semantic behavior is supplied by concrete type-system plugins.

## Integration points
Declaration contexts are used by function metadata, type lookup, expression parsing, declaration search, and user-facing context descriptions. They connect `Function::GetDeclContext()`, `CompilerDecl::GetDeclContext()`, and type-system lookup APIs.

## Risks
Containment and lookup semantics are plugin-defined, so behavior can vary across languages. The self-comparison fast path checks wrapper object identity, not semantic identity of two separate wrappers containing the same opaque context. Invalid contexts return quiet defaults, which can hide missing symbol/type-system state unless callers check validity.

## Test/build signals
Tests should cover invalid-context defaults, qualified-name generation, lookup with and without using declarations, method-context detection, language reporting, equality and inequality, and containment for nested namespaces/classes/functions in the active type system.
