# Research: sources/llvm-project/clang-tools-extra/clangd/index/Symbol.h

## Purpose
This header defines clangd's central `Symbol` model and the immutable slab container that owns symbol strings and supports lookup.

## Important APIs/Data Structures
`Symbol` stores ID, kind/language info, name/scope, declaration and definition locations, reference counts, origin, completion strings, documentation, type data, include headers, and flags. `IncludeHeaderWithReferences` records include spelling/reference counts/directives. `SymbolSlab` owns sorted symbols, and `SymbolSlab::Builder` deep-copies strings into a bump allocator.

## Control Flow
Collectors populate shallow `Symbol` objects, insert them into a builder, and freeze into a `SymbolSlab`. Consumers iterate slabs or call `find(SymbolID)` for binary-search lookup. `visitStrings()` centralizes ownership/interning for all string-like fields.

## Dependencies
It depends on `SymbolID`, `SymbolLocation`, `SymbolOrigin`, Clang index symbol types, LLVM bitmask enum support, string refs, and string savers.

## Integration Points
This type is used by nearly every file in this group: collection, merge, memory indexes, serialization, project-aware query wrappers, and stdlib indexing.

## Risks
The struct is explicitly shallow. Any caller storing symbols outside callback lifetimes must deep-copy through a slab or equivalent owner. Any new unowned field must be reflected in slab ownership, merge, and serialization code.

## Test/Build Signals
Tests should verify include directive bitmasks, flags, shallow/deep-copy behavior, lookup by ID, and compatibility with serialization and merge when fields are added.
