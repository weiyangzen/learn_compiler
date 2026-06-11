# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenMP/not-yet-implemented.c

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenMP/not-yet-implemented.c`
Purpose: grouped negative tests for unimplemented OpenMP CIR features. Important symbols: `do_things`, rejected `critical`, `single`, and `parallel if(i)` clause lowering. Dependencies/integration: `-verify` asserts both directive-class NYI and clause-kind NYI diagnostics. Risks/study notes: this file documents current unsupported surface and intended granularity of failure messages.
