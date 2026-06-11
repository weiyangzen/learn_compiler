# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONEntitySummaryEncoding.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Core/Serialization/JSONFormat/JSONEntitySummaryEncoding.cpp`
- Purpose: generic JSON entity-summary patcher that rewrites embedded entity-ID objects according to an old→new ID table during TU-linking.
- Important symbols: `patchEntityIdObject`, `patchRegularObject`, `patchObject`, `patchValue`, `patch`.
- Dependencies/integration: works on raw `llvm::json::Value` trees and relies on the JSON entity-ID sentinel key (`JSONEntityIdKey`) plus `JSONFormat` helpers.
- Risks/study notes: patching is schema-agnostic but convention-dependent: any JSON object with the entity-ID key is treated as an entity-ID object and must have size 1; nested arrays/objects are recursively traversed.
