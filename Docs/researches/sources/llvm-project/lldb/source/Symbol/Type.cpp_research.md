# Research: sources/llvm-project/lldb/source/Symbol/Type.cpp

## Purpose
`Type.cpp` implements LLDB's type-query and type-wrapper behavior: compiler-context matching, type search results, lazy symbol-file type resolution, byte-size calculation, compiler-type completion, name parsing, static/dynamic type wrappers, member-function views, and enum member metadata.

## Important APIs/Data Structures
- `CompilerContext` and `CompilerContextKind` represent semantic declaration/type context chains.
- `TypeQuery` parses names into context patterns and options such as exact matching, namespace strictness, module ignoring, and language filtering.
- `TypeResults` tracks searched symbol files and stores unique results in `TypeMap`.
- `SymbolFileType` lazily resolves a type UID through a `SymbolFile`.
- `Type` stores UID, name, byte size, symbol file, context, encoding UID/kind, declaration, compiler type, resolve state, and payload.
- `TypeAndOrName`, `TypeImpl`, `TypeMemberFunctionImpl`, and `TypeEnumMemberImpl` are convenience wrappers around compiler types and user-visible type information.

## Control Flow
`TypeQuery` parses qualified names with optional `struct`, `class`, `union`, `enum`, or `typedef` prefixes. Context matching works from innermost to outermost, skips anonymous namespaces when allowed, optionally ignores modules, and enforces exact matching when requested.

`Type` lazily resolves names from compiler types, resolves encoding types by UID, computes byte size from cached size, encoding type, layout compiler type, or architecture pointer size, and resolves compiler types by applying modifiers/pointers/references/typedefs to an encoding type. If no encoding type exists, it falls back to constructing variants of `void` from the C type system. Layout/full resolution completes forward declarations through `SymbolFile::CompleteType` and recursively resolves encoding types at the needed level.

`TypeImpl` preserves weak module references around static and dynamic `CompilerType` values. Most accessors first check whether the originating module still exists, then operate on dynamic type when requested or available.

## Dependencies
The file depends on `Module`, data buffers/extractors, logging, `Scalar`, `StreamString`, `CompilerType`, `ObjectFile`, `SymbolContextScope`, `SymbolFile`, `SymbolVendor`, `TypeList`, `TypeSystem`, `ExecutionContext`, `Process`, `Target`, LLDB enums, and LLVM string utilities.

## Integration Points
Symbol files create and resolve `Type` objects, type systems provide `CompilerType` operations, modules provide type systems and architecture pointer sizes, execution contexts/processes support memory reads, and `SymbolContext` sorting uses `TypeMap`/`TypeList` results. Public API-facing wrappers can hold module-sensitive type references after modules unload.

## Risks
- Encoding chains must not cycle; `GetEncodingMask` asserts the encoding type is not `this` but deeper cycles remain risky.
- Pointer-auth encoding cannot fall back to `void` without a valid encoding type and uses `llvm_unreachable`.
- Byte-size caching depends on execution context and may be wrong if size is context-dependent.
- `ReadFromMemory` can read host memory directly for host addresses; callers must ensure address validity.
- `TypeImpl` methods silently return invalid/empty results when the weak module has expired.

## Test/Build Signals
Tests should cover qualified-name parsing with templates, anonymous namespaces, exact and partial context matches, language filters, duplicate type results, encoding-based compiler-type construction, byte size for modifiers and pointers, forward/full completion, module-expired `TypeImpl` behavior, memory reads, and member-function/enum-member descriptions.
