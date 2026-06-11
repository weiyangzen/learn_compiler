# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/TUSummary.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/TUSummary.cpp`
- Purpose: JSON reader/writer for `TUSummary` files.
- Important symbols/config: `readTUSummary`, `writeTUSummary`; root fields are `"tu_namespace"`, `"id_table"`, `"linkage_table"`, and `"data"`. TU namespace is a single `BuildNamespace` object, not an array.
- Dependencies: `JSONFormatImpl.h`, `TUSummary.h`, `std::set`.
- Integration role: TU analogue of `LUSummary.cpp`, bridging persistent TU summary files to in-memory `TUSummary`.
- Risks: same schema strictness and exact linkage/id-table consistency checks as LU summaries; write path fails if any summary type lacks registered JSON `FormatInfo`.
- Study notes: TU/LU differences are mostly namespace shape and entity-name encoding, while the rest of the pipeline is intentionally parallel.
