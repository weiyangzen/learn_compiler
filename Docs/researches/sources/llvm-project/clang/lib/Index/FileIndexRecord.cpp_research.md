# Research: sources/llvm-project/clang/lib/Index/FileIndexRecord.cpp

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Index/FileIndexRecord.cpp`
- Purpose: implements per-file storage and presentation of indexed declaration/macro occurrences.
- Important symbols/configuration: lazy sorting flag `IsSorted`; `getDeclOccurrencesSortedByOffset()` uses `llvm::stable_sort`; `addDeclOccurence` and `addMacroOccurence` append `DeclOccurrence` records; `removeHeaderGuardMacros()` filters macros whose `MacroInfo` marks them as header guards; `print()` dumps filename/line/column plus decl or macro name.
- Dependencies: `FileIndexRecord.h`, `DeclTemplate.h`, `SourceManager`, `llvm::sys::path`.
- Integration role: backing container for indexing output keyed by file, with ordering normalized only on demand.
- Risks: mutable lazy-sort state means const reads mutate internal ordering; spelling uses `Occurence` typo consistently in API; print path assumes source locations can be resolved to presumed locations.
- Study notes: the use of canonical decl assertions in `addDeclOccurence` shows file records are intended to aggregate references against deduplicated symbol identities.
