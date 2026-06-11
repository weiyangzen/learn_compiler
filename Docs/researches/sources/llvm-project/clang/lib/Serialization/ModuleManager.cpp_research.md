# Research: sources/llvm-project/clang/lib/Serialization/ModuleManager.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/Serialization/ModuleManager.cpp`
- Purpose: manages loaded module/PCH files, deduplicates loads, tracks import graphs, checks staleness/signatures, integrates with the cache, and provides visitation order.
- Important symbols/configuration: `makeKey()` builds `ModuleFileKey` from cache-directory+suffix, in-memory buffer identity, or filesystem entry; `addModule()` is the main load path; `visit()` computes dependency-aware order; `setGlobalIndex()` and `moduleFileAccepted()` connect to `GlobalModuleIndex`.
- Dependencies: `FileManager`, `HeaderSearch`/`ModuleMap`, `GlobalModuleIndex`, `ModuleCache`, `ModuleFile`, `PCHContainerReader`, LLVM graph utilities.
- Integration role: central bridge between filesystem/in-memory module storage and the AST reader’s live `ModuleFile` graph; also owns root/PCH chains and reuses `ModuleFile` objects when the same backing key is requested again.
- Risks: freshness validation has multiple modes and intentionally ignores modtime for explicit/prebuilt modules in some distributed-build scenarios; modules scheduled `ToBuild` are treated as out-of-date failures; visit-order caching must be invalidated on removal and is manually maintained.
- Study notes: `visit()` topologically orders modules so importers are visited before dependencies, then supports pruning subgraphs based on visitor return value or global-index hit filtering.
