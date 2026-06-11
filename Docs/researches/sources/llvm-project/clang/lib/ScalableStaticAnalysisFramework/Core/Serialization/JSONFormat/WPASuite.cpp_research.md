# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/WPASuite.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/WPASuite.cpp`
- Purpose: JSON reader/writer for `WPASuite`, including per-analysis result codec dispatch.
- Important symbols/config: `analysisResultMapEntryFromJSON`, `analysisResultMapEntryToJSON`, `analysisResultMapFromJSON`, `analysisResultMapToJSON`, `readWPASuite`, `writeWPASuite`; root fields are `"id_table"` and `"results"`, and each result entry uses `"analysis_name"` plus `"result"`.
- Dependencies: `JSONFormatImpl.h`, `WPASuite.h`, `AnalysisResultRegistry` via `JSONFormat::AnalysisResultRegistry::instantiate`.
- Integration role: serialization boundary for whole-program analysis outputs; each plugin/core analysis can provide its own JSON codec while the suite format remains generic.
- Risks: successful deserialization depends on matching runtime registration of analysis result codecs; duplicate analysis names are rejected; `WPASuite` uses LU-style entity IDs (`luEntityIdTableFromJSON`), so consumers must agree on linked-entity identity semantics.
- Study notes: unlike summary serialization, result serialization does not use `ErrorBuilder` uniformly inside codec implementations; plugin codecs can surface raw LLVM errors directly.
