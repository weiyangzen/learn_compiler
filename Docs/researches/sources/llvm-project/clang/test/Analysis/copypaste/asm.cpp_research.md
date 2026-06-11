# Research: sources/llvm-project/clang/test/Analysis/copypaste/asm.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/asm.cpp`
Ensures the clone checker treats inline asm payload and volatility as meaningful differences. `foo1`, `foo2`, and `foo3` are structurally similar but must not be grouped as clones because the asm string or `volatile` modifier changes semantics.
