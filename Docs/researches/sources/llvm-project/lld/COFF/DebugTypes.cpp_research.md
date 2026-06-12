# Research: sources/llvm-project/lld/COFF/DebugTypes.cpp

## Purpose

`DebugTypes.cpp` implements CodeView type merging for COFF PDB generation. It supports regular object debug type streams, type server PDBs, objects that use type servers, precompiled-header producer objects, precompiled-header consumer objects, and global-hash-based type deduplication. Its job is to map source TPI/IPI type indices to destination PDB type indices and to produce merged type records when needed.

## Important APIs and data structures

- Concrete `TpiSource` subclasses include `TypeServerSource`, `TypeServerIpiSource`, `UseTypeServerSource`, `PrecompSource`, and `UsePrecompSource`.
- Factory functions create the correct `TpiSource` for regular objects, type server PDBs, type server users, PCH producers, and PCH users.
- `TpiSource::mergeDebugT` performs traditional CodeView merging for object-local `.debug$T` data using `mergeTypeAndIdRecords`.
- `TypeServerSource::mergeDebugT` merges TPI first, then IPI, from a referenced PDB.
- `UseTypeServerSource::getTypeServerSource` resolves and validates the referenced PDB by GUID/name, while `mergeDebugT` reuses the type server maps.
- `UsePrecompSource` locates the matching PCH source by signature or filename and prepends the PCH mapping before merging the consumer object.
- Global hash support includes `.debug$H` validation/loading, direct type hashing, `GHashTable`, `GHashCell`, `GHashState`, `TpiSource::fillMapFromGHashes`, `mergeUniqueTypeRecords`, and `TypeMerger::mergeTypesWithGHash`.
- Remapping helpers include `remapTypeIndex`, `remapRecord`, `remapTypesInTypeRecord`, and `remapTypesInSymbolRecord`.

## Control flow

Without global hashes, each source merges its debug type stream into `TypeMerger` tables and records index maps. Regular objects produce one shared map for TPI and IPI. Type server PDBs merge TPI and IPI separately, and users of a type server reuse the already-built maps after validating the referenced PDB. PCH users first merge or locate the PCH producer mapping, then merge their own records with the initial index map pre-filled.

With global hashes enabled, sources first load or compute ghashes. `TypeMerger::sortDependencies` orders type servers and PCH dependencies before ordinary objects. `mergeTypesWithGHash` loads hashes in parallel, sizes a fixed hash table, inserts every non-omitted type hash concurrently, sorts unique cells into TPI and IPI partitions, assigns destination PDB indices, asks dependency sources and object sources to remap and merge only unique records, collects function-ID-to-type mappings, and clears hash storage.

Record remapping walks CodeView type references inside records and replaces source indices with destination PDB indices. If a referenced index is invalid or unavailable, it emits diagnostics and substitutes `NotTranslated`.

## Dependencies

The implementation depends on CodeView record discovery, CodeView type merging utilities, PDB streams/sessions, object file debug chunks, LLVM error handling, parallel algorithms, BLAKE3 global type hashes, and COFF linker context mappings for type servers and PCH objects. It also relies on `ObjFile`, `PDBInputFile`, and `COFFLinkerContext` state that is declared in other headers.

## Integration points

- PDB writing uses the generated TPI/IPI maps and merged record buffers.
- `ObjFile` supplies `.debug$T`, `.debug$H`, and CodeView debug chunks.
- Type server support integrates with `PDBInputFile::findFromRecordPath` and context `typeServerSourceMappings`.
- PCH support integrates with context `precompSourceMappings` and object PCH signatures.
- Summary reporting fills type record counts and byte counts for linker diagnostics.
- Function ID to function type mappings are consolidated in `TypeMerger` for later PDB symbol/type consistency.

## Risks

Type index remapping is correctness-critical: TPI and IPI maps differ for type servers but are shared for regular object streams. PCH matching intentionally does not rely only on signature; it also validates record counts, and cross-platform path handling differs on Windows versus non-Windows hosts. Global hash merging uses a fixed-size concurrent hash table; table sizing, omitted `LF_ENDPRECOMP` records, item/type partitioning, and cell-to-PDB-index replacement must remain consistent. Errors are sometimes accumulated in `typeMergingError` and consumed in destructors, so ownership and error propagation need careful handling.

## Test/build signals

Important tests include `/Z7` object type merging, `/Zi` type server use, missing or stale type server PDB diagnostics, PCH producer/consumer matching, `.debug$H` loading, fallback hashing, ghash deduplication, TPI/IPI separation, function ID remapping, and summary counts. PDB validation tools and linker tests that inspect produced PDB type streams are the best signals; compile-only tests will not catch incorrect type index maps.
