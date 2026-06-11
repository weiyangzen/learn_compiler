# Research: sources/llvm-project/clang/test/Modules/concept_differ.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/concept_differ.cpp`
Purpose: checks ambiguity when two modules define same concept name `A` with different bodies. Role: concept name lookup and module merge regression. Risk: ambiguity is expected; semantics of the concepts themselves are irrelevant.
