# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Serialization/JSONFormatTest/JSONFormatTest.cpp

Source group: `group-006126-62e334545217`
Grouped report: `Docs/researches/groups/group-006126-62e334545217_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/Serialization/JSONFormatTest/JSONFormatTest.cpp`
- Purpose: shared fixture implementation and normalization helpers for JSON serialization tests across TU/LU resolved and encoding forms.
- Important symbols: filesystem helpers (`makeDirectory`, `makeSymlink`, `setPermission`, `writeJSON`, `readJSONFromFile`), `permissionsAreEnforced()`, normalization pipeline (`normalizeIDTable`, `normalizeLinkageTable`, `normalizeSummaryData`, `normalizeData`, `normalizeSummaryJSON`), and `SummaryTest::readWriteCompare()`.
- Dependencies: `JSONFormatTest.h`, production `JSONFormat`, LLVM JSON/filesystem/error utilities, registry support for test format infos.
- Integration role: normalizes order-sensitive JSON arrays so round-trip tests compare semantic equality rather than emission order; also registers several test-only JSON `FormatInfo` handlers for custom `EntitySummary` types.
- Risks: normalization is strict about schema shape and returns detailed errors if the produced JSON deviates; tests therefore double as schema validators. Permission probing has environment-specific skip logic.
- Study notes: registered test summary types cover success (`Pairs...`, `Tags...`) and failure cases (`Null...`, `Mismatched...`). `Pairs...` specifically exercises entity-id reference serialization via `ToJSON`/`FromJSON`.
