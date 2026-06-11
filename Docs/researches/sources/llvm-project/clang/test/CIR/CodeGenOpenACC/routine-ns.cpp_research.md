# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-ns.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-ns.cpp`
Purpose: namespace-scope variant of routine tests for functions and lambdas. Important symbols: `NS1::NSFunc1`, `NS1::Lambda1`, `NS1::Lambda2`, `force_emit`. Dependencies/integration: verifies qualified lookup through namespaces and accumulation of multiple routine refs on the same function. Risks/study notes: mostly mirrors anonymous/global tests, but with explicit namespace qualification in pragmas.
