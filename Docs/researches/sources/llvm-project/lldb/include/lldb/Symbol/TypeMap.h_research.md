# Research: sources/llvm-project/lldb/include/lldb/Symbol/TypeMap.h

## Purpose
`TypeMap.h` declares a type-result container keyed by type UID. It supports duplicate UIDs and unique insertion by `TypeSP`, making it suitable for type lookup results.

## Important APIs and Data Structures
`lldb_private::TypeMap` stores `std::multimap<lldb::user_id_t, lldb::TypeSP> m_types`. It supports `Clear`, `Dump`, `Insert`, `InsertUnique`, `Empty`, `GetSize`, indexed access, `FirstType`, iterable range access, const/mutable `ForEach`, and `Remove`.

## Control Flow
Type search code inserts matches as they are found, usually through `TypeResults::InsertUnique`. Consumers can get the first match, iterate all matches, or remove entries. The multimap key allows several type objects to share a user ID when needed.

## Dependencies
The header includes `Type.h`, iterable helpers, LLDB private declarations, functional callbacks, and maps.

## Integration Points
`TypeMap` is used by `TypeResults`, `SymbolContext::SortTypeList`, `SymbolVendor`, and public/API type listing paths. It provides the common collection for type queries that may return multiple matches.

## Risks
UID-keyed ordering may not correspond to lookup relevance. `InsertUnique` uniqueness semantics depend on implementation and likely pointer identity, not structural equivalence. Like `TypeList`, no locking is visible. Indexed access over a multimap is potentially linear.

## Test/Build Signals
Tests should cover duplicate UID insertion, unique insertion rejection, removal, first-type behavior, iteration order, dumping, and empty/clear behavior.
