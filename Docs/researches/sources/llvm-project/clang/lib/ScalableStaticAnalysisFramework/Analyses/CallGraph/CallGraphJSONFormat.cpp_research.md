# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphJSONFormat.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Analyses/CallGraph/CallGraphJSONFormat.cpp`
- Purpose: JSON serializer/deserializer for `CallGraphSummary`.
- Important symbols: `serialize`, `deserialize`, error message templates, `CallGraphJSONFormatInfo`, registry registration for `JSONFormat::FormatInfo`.
- Dependencies/integration: uses SSAF `EntityId` JSON conversion callbacks, `ErrorBuilder`, LLVM JSON arrays/objects, and summary-name-based format registration.
- Risks/study notes: schema is strict and field-name driven (`pretty_name`, `direct_callees`, `virtual_callees`, `def`); deserialization performs contextual error wrapping, so this file is a good reference for expected SSAF JSON validation style.
