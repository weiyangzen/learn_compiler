# Research: sources/llvm-project/lldb/source/Symbol/CompilerDecl.cpp

## Purpose
`CompilerDecl.cpp` implements `CompilerDecl`, a small language-neutral handle for declarations owned by a `TypeSystem`. It forwards declaration queries to the active type-system plugin while preserving the opaque declaration pointer.

## Important APIs/data structures
- `CompilerDecl` stores a `TypeSystem` pointer and an opaque declaration handle.
- Query methods include `GetName()`, `GetMangledName()`, `GetDeclContext()`, `GetType()`, `GetFunctionReturnType()`, `GetNumFunctionArguments()`, `GetFunctionArgumentType()`, `GetCompilerContext()`, and `GetConstantValue()`.
- Equality operators compare both the type system and opaque declaration pointer.

## Control flow
Every public query directly calls the corresponding `TypeSystem::Decl*` or `TypeSystem::GetTypeForDecl()` method using `m_opaque_decl`. No local parsing, caching, or validity fallback is implemented in this source; callers are expected to hold a valid declaration handle.

## Dependencies
The file depends on `CompilerDeclContext`, `CompilerType`, `TypeSystem`, `Scalar`, `ConstString`, and the concrete type-system implementations that understand the opaque declaration.

## Integration points
`CompilerDecl` bridges symbol-layer code to Clang or other language plugins. It is used by declaration lookup, type lookup, expression support, static field lookup from `CompilerType`, and `DeclVendor::FindTypes()` when declarations need to become `CompilerType` values.

## Risks
Because methods do not check `IsValid()` before dereferencing `m_type_system`, invalid handles can crash. Equality is pointer identity within a type system, not semantic declaration equivalence across separate ASTs. Return types and argument types are only as complete and accurate as the backing type-system plugin.

## Test/build signals
Coverage should compile against the `TypeSystem` declaration API and exercise valid declaration handles for names, mangled names, contexts, function signatures, compiler contexts, and constant values. Negative tests should live at call sites that avoid invoking these methods on invalid `CompilerDecl` instances.
