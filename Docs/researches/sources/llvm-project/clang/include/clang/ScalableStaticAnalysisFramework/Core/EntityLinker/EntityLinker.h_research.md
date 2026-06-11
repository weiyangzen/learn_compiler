# Research: sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.h`
- Purpose: links multiple TU summary encodings into one LU summary encoding by deduplicating entities and patching references.
- Important symbols: `EntityLinker`, `link`, `takeOutput`, private `resolveEntity`, `resolve`, `merge`, `patch`, `ProcessedTUNamespaces`.
- Dependencies/integration/risk: operates on serialized `TUSummaryEncoding`/`LUSummaryEncoding` plus linkage/name data; documented fatal behavior for corrupted input makes encoding integrity a hard contract.
