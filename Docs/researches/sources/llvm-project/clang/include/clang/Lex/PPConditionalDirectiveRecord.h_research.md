# Research: sources/llvm-project/clang/include/clang/Lex/PPConditionalDirectiveRecord.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/PPConditionalDirectiveRecord.h`

- **Purpose:** Specialized `PPCallbacks` implementation that records conditional-preprocessing regions and answers source-location queries against them.
- **Important symbols / deps:** Stores active nesting in `CondDirectiveStack` and flattened source-ordered records in `CondDirectiveLocs`; `CondDirectiveLoc::Comp` uses `SourceManager::isBeforeInTranslationUnit` for ordering. Public queries are `rangeIntersectsConditionalDirective`, `areInDifferentConditionalDirectiveRegion`, and `findConditionalDirectiveRegionLoc`.
- **Integration / risks / study notes:** It overrides only conditional callbacks (`If*`, `Elif*`, `Else`, `Endif`), so it is intended to be registered as a passive recorder beside normal preprocessing. Correctness depends on source-order comparisons across file/macro locations; that makes `SourceManager` semantics central. Implementation details for region creation and query algorithms are not visible here.
