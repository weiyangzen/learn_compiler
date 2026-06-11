# Research: sources/llvm-project/clang/unittests/Analysis/FlowSensitive/RecordOpsTest.cpp

Source group: `group-006112-fc3ffcf1a279`
Grouped report: `Docs/researches/groups/group-006112-fc3ffcf1a279_research.md`

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/RecordOpsTest.cpp`
- Purpose: validates record-copy and record-equality utilities over modeled storage/value graphs.
- Important symbols: `runDataflow` wraps `checkDataflowWithNoopAnalysis`; `getFieldNamed` resolves record fields; tests exercise `copyRecord` and `recordsEqual` across normal fields, reference fields, nested records, synthetic fields, and base/derived relationships.
- Dependencies/integration: relies on `RecordStorageLocation`, `Environment`, synthetic-field callbacks, and `TestingSupport` helpers like `getLocForDecl`, `findValueDecl`, and `getFieldValue`.
- Risks/study notes: this is storage-graph behavior, not C++ object semantics. Tests verify pointer/value aliasing decisions after copy and equality checks, including explicit shared-base copying via `copyRecord(..., B.getType())`, which matters for inheritance-sensitive modeling.
