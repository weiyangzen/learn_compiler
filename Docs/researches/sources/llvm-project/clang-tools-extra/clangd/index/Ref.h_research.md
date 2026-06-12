# Research: sources/llvm-project/clang-tools-extra/clangd/index/Ref.h

## Purpose
Defines reference kinds, individual source occurrences, and the slab container used to store references compactly.

## Important APIs/data structures
`RefKind` is a bitmask covering declaration, definition, reference, spelled, call, and all. `Ref` stores `SymbolLocation`, kind, and containing symbol ID. `RefSlab` stores sorted pairs of symbol ID and `ArrayRef<Ref>`. `RefSlab::Builder` owns interned strings and a deduplicating `DenseSet<Entry>`.

## Control flow
Clients insert `(SymbolID, Ref)` pairs into the builder, then freeze it into a slab. The slab exposes iteration over symbol groups and aggregate counts.

## Dependencies
Depends on `SymbolID`, `SymbolLocation`, LLVM hashing/allocator/string saver, and standard containers.

## Integration points
Used by collectors, memory indexes, merge logic, serialization, and contained-reference queries. `Ref::Container` supports call hierarchy/outgoing-call features.

## Risks
`Ref` is shallow and its `FileURI` must outlive users, normally through a slab arena. Dense-set equality ignores `Container` except indirectly through stored value comparisons elsewhere, so two refs at the same symbol/location/kind but different containers can collapse.

## Test/build signals
Tests should cover bitmask operations, ordering/equality, slab lifetime, duplicate handling, and `bytes()`/`numRefs()` accounting.
