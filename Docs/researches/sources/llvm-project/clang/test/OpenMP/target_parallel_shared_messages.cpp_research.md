# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_shared_messages.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_shared_messages.cpp`
- Purpose: semantic test for `shared(...)` on `target parallel`, focused on syntax and clause-conflict rules rather than lowering.
- Important symbols/configuration: uses incomplete `S1`, const globals/arrays, class objects, threadprivate variables (`h`, `B::x`), and conflicting `private/shared` or `firstprivate/shared` combinations.
- Dependencies/integration: pure `-verify` coverage of OpenMP data-sharing semantics on the combined `target parallel` directive.
- Risks/study notes: simpler than the private/reduction files but still note-driven; the core rule set demonstrated is that `shared` accepts many ordinary objects, but rejects threadprivate storage and variables already fixed as `private` or `firstprivate`.
