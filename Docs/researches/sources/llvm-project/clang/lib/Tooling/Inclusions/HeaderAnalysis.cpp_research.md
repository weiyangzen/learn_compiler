# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/HeaderAnalysis.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/HeaderAnalysis.cpp`
Provides heuristics for deciding whether headers are self-contained and for parsing IWYU-style pragmas/comments. Important helpers are `isIf`, `isErrorAboutInclude`, `isDontIncludeMeHeader`, `isImportLine`, `getFileContents`, `isSelfContainedHeader`, `codeContainsImports`, and `parseIWYUPragma`. Dependencies are `SourceManager`, `HeaderSearch`, file buffers, and string scanning; integration role is policy/analysis support for include-cleanup tooling. Risks are explicitly heuristic: only the first ~100 lines/10KB are scanned, `#if` plus following `#error includ*` can misclassify platform-guarded headers, and pragma parsing intentionally diverges a bit from IWYU tokenization rules.
