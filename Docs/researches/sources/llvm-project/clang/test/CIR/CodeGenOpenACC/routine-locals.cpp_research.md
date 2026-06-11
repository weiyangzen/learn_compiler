# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-locals.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-locals.cpp`
Purpose: verifies local-scope routine pragmas applied inside a function to globals and local lambdas. Important symbols: `GlobalFunc`, `InFunc`, `Lambda1`, `Lambda2`. Dependencies/integration: tests that local pragma context still records routine metadata on the referenced callable and that emission happens only once when call sites force materialization. Risks/study notes: scope-sensitive pragma attachment is easy to mishandle; this file isolates that path.
