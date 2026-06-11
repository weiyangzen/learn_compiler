# Research: sources/llvm-project/clang/test/SemaCXX/warn-consumed-analysis.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-consumed-analysis.cpp`
Purpose: large behavioral suite for the consumed-state analysis (`-Wconsumed`), testing typestate attributes, control-flow propagation, constructors/moves/assignments, temporaries, loops, conditionals, returns, destructor state requirements, parameter annotations, and an alternate `Status` use-case model. Important symbols are attribute macros, `ConsumableClass<T>`, `DestructorTester`, `StatusUseCaseTests::Status`, and dozens of scenario functions. Integration role: this is effectively the semantic acceptance suite for Clang’s consumed-dataflow analysis. Risks/study notes: warnings depend on inferred object state (`consumed`/`unconsumed`/`unknown`), so branches and loops are central; many tests exist to verify merge behavior and destructor checks, not just method-call gating.
