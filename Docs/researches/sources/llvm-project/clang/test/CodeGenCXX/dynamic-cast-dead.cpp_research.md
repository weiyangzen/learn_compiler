# Research: sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-dead.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-dead.cpp`

- Purpose: ensures an unused `dynamic_cast` result is optimized away at high optimization.
- Important symbols/config: single function `foo(A* a)` assigning `dynamic_cast<B*>(a)` to a dead local.
- Dependencies/integration: checks that CodeGen/optimizer pipeline does not preserve unnecessary `__dynamic_cast` calls when result has no side effects.
- Risks/study notes: extremely narrow regression test; it depends on optimization level (`-O3`) and dead-code behavior, not dynamic-cast semantics broadly.
