# Research: sources/llvm-project/clang/include/clang/Lex/PreprocessingRecord.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/PreprocessingRecord.h`

- **Purpose:** Defines the persistent record of preprocessing events used by tooling, AST serialization, and detailed macro/include history tracking.
- **Important symbols / deps:** Core hierarchy is `PreprocessedEntity` with concrete `MacroDefinitionRecord`, `MacroExpansion`, and `InclusionDirective`; allocation is forced through `PreprocessingRecord`’s `llvm::BumpPtrAllocator` via custom `operator new`. `ExternalPreprocessingRecordSource` supports lazy loading of entities and skipped ranges from serialized sources.
- **Integration / risks / study notes:** `PreprocessingRecord` itself is a `PPCallbacks` sink, so `Preprocessor::createPreprocessingRecord()` wires it directly into the event stream. The iterator design is unusual: loaded external entities are indexed with negative positions to preserve source order across chained sources. Study the caching (`CachedRangeQuery`), macro-definition map, and loaded/local ID scheme carefully, because they are central to performance and serialization correctness.
