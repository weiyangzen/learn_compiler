# Research: sources/llvm-project/clang/lib/Serialization/GlobalModuleIndex.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/Serialization/GlobalModuleIndex.cpp`
- Purpose: reads and writes the global module index file `modules.idx`, which maps module metadata and “interesting” identifiers to PCM/module files for faster lookup across the module cache.
- Important symbols/configuration: `GLOBAL_INDEX_BLOCK_ID`, `IndexRecordTypes`, `IndexFileName`, `CurrentVersion`; reader-side `IdentifierIndexReaderTrait` / `IdentifierIndexTable`; writer-side `GlobalModuleIndexBuilder`, `ModuleFileInfo`, `ImportedModuleFileInfo`, and `IdentifierIndexWriterTrait`.
- Dependencies: LLVM bitstream APIs, `OnDiskHashTable`, `FileManager`, `ModuleFile`, `PCHContainerReader`, sandbox disable helpers, lock-file coordination, directory iteration, and AST serialization record IDs like `IMPORT`, `IDENTIFIER_TABLE`, `SIGNATURE`.
- Integration role: `readIndex()` loads `modules.idx`; `loadedModuleFile()` reconciles already-open `ModuleFile`s against index entries; `lookupIdentifier()` returns loaded `ModuleFile*` hits; `writeIndex()` scans `.pcm` files in a cache directory, parses their control / AST / unhashed-control blocks, then emits a merged identifier index and module dependency records.
- Risks: module matching is name-based with a FIXME for path separators; validation is mixed between signature and size/mtime and can fail conservatively; lock contention intentionally aborts index rebuilds; `getModuleDependencies()` indexes `Modules[I]` while iterating `StoredDependencies`, which looks suspicious because it ignores the stored dependency ID values.
- Study notes: the file format is custom bitcode with `BCGI` signature, version-gated metadata, explicit module records, and an on-disk chained hash table blob for identifier lookup.
