# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-anon-ns.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-anon-ns.cpp`
Purpose: verifies `#pragma acc routine` attachment for functions and lambdas in an anonymous namespace. Important symbols: `NSFunc1`, `Lambda1`, `Lambda2`, `force_emit`; function attributes carry `acc.routine_info`, and distinct `acc.routine` ops are emitted for direct and later-qualified pragmas. Dependencies/integration: couples semantic routine collection with CIR emission for unnamed internal-scope entities. Risks/study notes: anonymous-namespace naming/mangling is implementation-sensitive, so the test intentionally pattern-matches rather than hardcodes full names.
