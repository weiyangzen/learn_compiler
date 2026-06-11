# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/StorageLocation.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/StorageLocation.h`
- Purpose: models abstract memory locations in the flow-sensitive store/heap.
- Important symbols/configuration: base `StorageLocation` has `Kind` and `QualType`; `ScalarStorageLocation` covers indivisible scalars/pointers/references; `RecordStorageLocation` stores child field locations and named synthetic fields, with mutable reference-field locations.
- Dependencies/integration/risks/study notes: tightly coupled with `Environment` and `Value`; record locations flatten accessible base-class members and permit synthetic fields for logical state; union modeling is explicitly incomplete and currently struct-like.
