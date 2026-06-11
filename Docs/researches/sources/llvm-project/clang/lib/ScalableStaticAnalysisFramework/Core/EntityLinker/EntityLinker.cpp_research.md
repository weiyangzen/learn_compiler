# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/EntityLinker/EntityLinker.cpp`
- Purpose: links TU summaries into a link-unit summary by resolving per-TU entity IDs/namespaces, merging summary payloads, and patching embedded entity references.
- Important symbols: `resolveNamespace`, `resolveEntity`, `resolve`, `merge`, `patch`, `link`; `Output.IdTable`, `Output.LinkageTable`, `ProcessedTUNamespaces`.
- Dependencies/integration: depends on encoded summary abstractions (`TUSummaryEncoding`, `EntitySummaryEncoding`), `EntityName`, `EntityLinkage`, `NestedBuildNamespace`, and `ErrorBuilder`.
- Risks/study notes: `Internal`/`None` linkage collisions are treated as fatal logic/data corruption, while `External` collisions are allowed; patching assumes every referenced old ID exists in the resolution table, making encoder/decoder consistency essential.
