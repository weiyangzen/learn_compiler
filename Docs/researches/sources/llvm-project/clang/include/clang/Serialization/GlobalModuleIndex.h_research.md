# Research: sources/llvm-project/clang/include/clang/Serialization/GlobalModuleIndex.h

Source group: `group-004813-bbe879d209fe`
Grouped report: `Docs/researches/groups/group-004813-bbe879d209fe_research.md`

## `sources/llvm-project/clang/include/clang/Serialization/GlobalModuleIndex.h`
- Purpose: declares a global identifier index spanning multiple module files in one module-cache subdirectory.
- Important symbols: `GlobalModuleIndex::ModuleInfo` stores module filename, size, mtime, direct dependencies, and later-resolved `ModuleFile *`; `readIndex` / `writeIndex` load and build the index; `lookupIdentifier` returns a `HitSet` of modules containing a name.
- Dependencies: uses a lazily-held `MemoryBuffer`, an opaque identifier hash table, `serialization::ModuleFile`, `FileManager`, and `PCHContainerReader`.
- Integration role: this is a performance accelerator and discovery aid for module lookup. The comments explicitly position it as answering “which modules know about identifier X?” including modules not yet imported into the current translation.
- Risks: index staleness is built into the design. The class tracks unresolved modules and supports gaps in its module vector because cache contents can change after the index was built.
- Study notes: the opaque `IdentifierIndex` and `createIdentifierIterator()` hint that the real on-disk format lives in implementation files; here the key takeaway is the high-level contract and stale-index tolerance.
