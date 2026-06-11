# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals.cpp`
Purpose: tests `#pragma acc routine` on global-scope lambdas and function declarations, including repeated pragmas on the same entity. Important symbols: `Lambda1`, `Lambda2`, `GlobalFunc1`, `GlobalFunc2`, `force_emit`; `acc.routine_info` contains multiple routine refs when duplicated. Dependencies/integration: confirms routine metadata accumulation before emission. Risks/study notes: duplication is intentional here; this distinguishes “multiple routine attributes preserved” from deduplication behavior.
