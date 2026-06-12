# Research: sources/llvm-project/lld/COFF/TypeMerger.h

## Purpose
Declares the COFF PDB type-merging coordinator. It collects CodeView type and item records from TPI sources, optionally uses global hashes for duplicate elimination, and exposes merged TPI/IPI builders for PDB emission.

## Important APIs/Data Structures
`TypeMerger` owns `typeTable` and `idTable` as `llvm::codeview::MergingTypeTableBuilder` instances. `funcIdToType` maps PDB function ID type indices to function type indices after global-hash merging. `tpiCounts` and `ipiCounts` are summary histograms. `dependencySources` and `objectSources` partition `TpiSource` inputs after dependency sorting. Public methods include the constructor, destructor, `getTypeTable`, `getIDTable`, `mergeTypesWithGHash`, and `sortDependencies`; private `clearGHashes` resets global hash state.

## Control Flow
Consumers construct `TypeMerger` with a `COFFLinkerContext` and allocator, sort dependency and object TPI sources, then either access direct merging builders or invoke global-hash merging when `/DEBUG:GHASH` is enabled. Accessors assert that global hashes are not enabled when returning normal builders.

## Dependencies
The header depends on COFF context/config/debug type declarations, common timers, CodeView merging and type hashing, LLVM allocators, atomics, dense maps, and type indices.

## Integration Points
PDB creation code uses this class to merge type records before writing PDB TPI and IPI streams. `DebugTypes.h` supplies `TpiSource`. Configuration flags in `COFFLinkerContext` select global-hash behavior and summary collection.

## Risks
Accessing `getTypeTable` or `getIDTable` under `/DEBUG:GHASH` violates assertions. Dependency ordering must be correct for type servers and PCH objects before dependent object sources. Global-hash state cleanup is private and must remain synchronized with merge lifetime.

## Test/Build Signals
Relevant tests are PDB/CodeView type merging, `/DEBUG:GHASH`, type-server/PCH dependency ordering, and summary-output tests. Build signals include changes in LLVM CodeView builder APIs and `TpiSource` declarations.
