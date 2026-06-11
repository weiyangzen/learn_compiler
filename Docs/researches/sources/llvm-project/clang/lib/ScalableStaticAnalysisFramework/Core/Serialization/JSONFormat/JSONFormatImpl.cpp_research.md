# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONFormatImpl.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONFormatImpl.cpp`
- Purpose: core JSON serialization/deserialization implementation for SSAF model objects, summaries, encodings, and WPA results; also registers the `"json"` `SerializationFormat` and the JSON-specific registries.
- Important symbols/config: `SSAFJSONFormatAnchorSource`, `LLVM_DEFINE_REGISTRY` for `JSONFormat::FormatInfo` and `AnalysisResultRegistry::Codec`, `RegisterJSONFormat("json", ...)`, `readJSON`, `writeJSON`, and the large family of `*FromJSON`/`*ToJSON` helpers. File schema uses keys like `"kind"`, `"name"`, `"usr"`, `"suffix"`, `"namespace"`, `"id_table"`, `"linkage_table"`, `"summary_name"`, `"summary_data"`, and entity IDs as `{"@": <u64>}`.
- Dependencies: LLVM JSON, filesystem, memory buffer, registry, `ErrorBuilder`, model string-conversion helpers, summary/entity abstractions, and registry-driven `FormatInfo`/analysis-result codecs.
- Integration role: this is the normalization layer between persistent JSON and in-memory SSAF types. Higher-level readers/writers in `TUSummary.cpp`, `LUSummary.cpp`, `WPASuite.cpp`, and encoding files delegate almost all field-level parsing here.
- Risks: heavy reliance on exact JSON schema and exact registered summary/analysis names; duplicate map insertions are rejected; `entitySummaryToJSON`/`entityDataMapEntryToJSON` use fatal paths for impossible internal mismatches; `encodingDataMapEntryToJSON` uses unchecked `static_cast` to `JSONEntitySummaryEncoding`; write path refuses overwrites and only lightly validates parent directory existence.
- Study notes: the file is structured by data type and reuses small shared helpers (`entityNameCoreFromJSON`, `entityIdTableFromJSONImpl`, `entityIdTableEntryIdFromJSON`) to keep TU/LU handling symmetric. Linkage-table parsing is stricter than simple map loading because it verifies exact correspondence with `IdTable`.
