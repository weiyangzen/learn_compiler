# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-clauses.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-clauses.cpp`
Purpose: verifies non-bind routine clauses like `seq`, `worker`, `vector`, `gang`, `gang(dim:N)`, and `nohost`. Important symbols: `Func1`..`Func12`, `Value`; checks assert `acc.routine` op spellings and constant-folded `gang(dim: 2 : i64)` from a `constexpr`. Dependencies/integration: tests clause normalization from pragma parsing through CIR routine metadata emission. Risks/study notes: notable detail is that some `nohost` source occurrences are not repeated in every CHECK line, so the file is more about positive clause emission than exhaustive clause canonicalization.
