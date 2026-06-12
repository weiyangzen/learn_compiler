# Research: sources/llvm-project/clang-tools-extra/clang-doc/Representation.h

## Purpose
Declares clang-doc's in-memory documentation model: comments, references, scopes, types, symbols, records, namespaces, enums, functions, typedefs, concepts, variables, friends, and the global generation context.

## Important APIs/Data Structures
The central base types are `Info`, `SymbolInfo`, `Reference`, `ScopeChildren`, and `ClangDocContext`. Specialized records include `NamespaceInfo`, `RecordInfo`, `FunctionInfo`, `EnumInfo`, `TypedefInfo`, `ConceptInfo`, `VarInfo`, `FriendInfo`, `BaseRecordInfo`, and template/comment helpers. It also defines arena helpers, `DocList`, `InfoNode`, `SymbolID`, `InfoType`, `CommentKind`, and `OutputFormatTy`.

## Control Flow
This header is mostly declarative. Data is created by serialization, merged by `Representation.cpp`, read/written by bitcode and YAML/JSON/HTML/Markdown generators, and routed through `ClangDocContext`. Constructors intern strings and array/list fields are intended to point into bump-pointer arenas.

## Dependencies
It pulls in Clang AST type/specifier/diagnostic APIs, tooling execution context, LLVM allocators, string savers, mutexes, intrusive lists, `SmallVector`, and standard optional/string/memory utilities.

## Integration Points
Every clang-doc subsystem uses this header as the shared contract. `Serialize.h` fills these structures from AST declarations, `ClangDocMain.cpp` holds a `ClangDocContext`, and generators map these structures to output formats.

## Risks
Arena allocation requires trivially destructible fields, enforced by static assertions. Adding owning containers or destructors breaks that assumption. Many arrays are `ArrayRef`, so copied objects must deep-copy when crossing arenas. `InfoType` additions must be propagated to serializers, mergers, generators, and YAML traits.

## Test/Build Signals
Compile-time static assertions are the first signal for unsafe representation changes. Behavioral tests should validate serialization/generation round trips for every `InfoType`, template specializations, comments, inherited bases, friends, concepts, and path/link fields.
