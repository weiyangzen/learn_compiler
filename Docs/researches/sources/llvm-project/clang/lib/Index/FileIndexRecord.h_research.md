# Research: sources/llvm-project/clang/lib/Index/FileIndexRecord.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Index/FileIndexRecord.h`
- Purpose: declares `FileIndexRecord`, the per-file occurrence store used by the indexing subsystem.
- Important symbols/configuration: fields `FID`, `IsSystem`, mutable `IsSorted`, mutable `std::vector<DeclOccurrence> Decls`; public APIs for sorted retrieval, adding decl/macro occurrences, stripping header-guard macros, and debug printing.
- Dependencies: `SourceLocation`, `DeclOccurrence`, `IndexSymbol`, LLVM `ArrayRef`/`SmallVector`, `MacroInfo`/`Decl` types via included headers.
- Integration role: compact state object passed around indexing flows to accumulate and later emit file-local symbol data.
- Risks: public API exposes order-sensitive behavior but only guarantees sorted order through one accessor; mutation through `mutable` can surprise consumers in concurrent contexts.
- Study notes: read alongside the `.cpp` to see the intended lifecycle: append unsorted during indexing, sort lazily for serialization/output, optionally scrub preprocessing noise.
