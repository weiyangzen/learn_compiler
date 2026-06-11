# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-device_type.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-device_type.cpp`
Purpose: validates `device_type(...)` scoping and combination with routine level kinds, especially multiple per-device routine entries. Important symbols: `Func1`..`Func14`; checks show how a single routine becomes one `acc.routine` op carrying separate device-type-tagged variants or `gang(dim)` values. Dependencies/integration: exercises clause grouping/merging logic in OpenACC CIR lowering. Risks/study notes: semantics around repeated `gang` clauses and mixed device partitions are easy to regress; this file is a concrete expected serialization table.
