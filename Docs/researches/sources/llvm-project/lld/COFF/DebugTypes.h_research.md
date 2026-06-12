# Research: sources/llvm-project/lld/COFF/DebugTypes.h

## Purpose

`DebugTypes.h` declares the COFF PDB type-source abstraction used during CodeView type merging. It defines `TpiSource`, the common interface and state holder for all sources of TPI/IPI records, and declares factories for regular object files, type server PDBs, type-server users, and precompiled-header producer/consumer objects.

## Important APIs and data structures

- `TpiSource::TpiKind` distinguishes `Regular`, `PCH`, `UsingPCH`, `PDB`, `PDBIpi`, and `UsingPDB` sources.
- `mergeDebugT(TypeMerger *)` builds source-to-destination type index maps using traditional CodeView merging.
- `loadGHashes` and `remapTpiWithGHashes` support global-hash-based deduplication.
- `remapTypeIndex`, `remapRecord`, `remapTypesInSymbolRecord`, and `remapTypesInTypeRecord` update embedded CodeView type references.
- `mergeUniqueTypeRecords`, `mergeTypeRecord`, `fillMapFromGHashes`, `assignGHashesFromVector`, and `fillIsItemIndexFromDebugT` are protected helpers for subclasses and ghash mode.
- Public state includes source kind, ownership flag for ghash storage, source index, `endPrecompIdx`, owning `ObjFile`, accumulated type merging error, index map storage, `tpiMap`, `ipiMap`, global hashes, function-ID mappings, item-index bit vector, unique type list, merged TPI/IPI buffers, and summary counters.
- `MergedInfo` stores merged record bytes, record sizes, and record hashes.
- Factory functions are `makeTpiSource`, `makeTypeServerSource`, `makeUseTypeServerSource`, `makePrecompSource`, and `makeUsePrecompSource`.

## Control flow

The debug/PDB pipeline creates one `TpiSource` per relevant object or PDB dependency. Dependency sources identify themselves through `isDependency` so the merger can process them before ordinary objects. In traditional mode, callers invoke `mergeDebugT` and then use `tpiMap`/`ipiMap` to rewrite symbol and type records. In ghash mode, sources load hash arrays, the merger builds global destination indices, and each source remaps and merges only unique records. Remapping APIs operate on mutable CodeView record bytes after maps are available.

## Dependencies

The header depends on LLD common LLVM aliases, LLVM `BitVector`, `DenseMap`, CodeView type-index discovery and records, LLVM errors, and memory buffers. It forward-declares `ObjFile`, `PDBInputFile`, `TypeMerger`, `GHashState`, `COFFLinkerContext`, and PDB stream/session types. It aliases `GloballyHashedType` and `TypeIndex` from LLVM CodeView.

## Integration points

- `DebugTypes.cpp` implements the declared behavior and concrete subclasses.
- PDB generation consumes `tpiMap`, `ipiMap`, `mergedTpi`, `mergedIpi`, and function ID mappings.
- Object file parsing assigns `ObjFile::debugTypes` and creates appropriate source kinds from CodeView dependency records.
- Type server and PCH context mappings depend on the factory-created source objects.
- Summary diagnostics read `nbTypeRecords` and `nbTypeRecordsBytes`.

## Risks

The class exposes many mutable fields because type merging spans multiple phases; callers must respect ordering between source creation, dependency sorting, map generation, remapping, and merged-record consumption. `ownedGHashes` controls manual deletion of hash arrays, so incorrect ownership can leak or double-free memory. `endPrecompIdx` has special semantics for PCH validation and omission from final ghash tables. Misclassifying a source kind can cause dependency ordering or TPI/IPI map reuse bugs.

## Test/build signals

Tests should cover all `TpiKind` paths, traditional and ghash merging, map availability before remapping, PCH `LF_ENDPRECOMP` handling, type server TPI/IPI reuse, and error propagation through `typeMergingError`. Header build failures catch API mismatches, but PDB stream inspection is required to validate correct maps and merged record buffers.
