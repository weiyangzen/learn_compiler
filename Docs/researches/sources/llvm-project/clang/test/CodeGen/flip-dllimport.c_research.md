# Research: sources/llvm-project/clang/test/CodeGen/flip-dllimport.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/flip-dllimport.c`
Purpose: regression that a previously used `dllimport` declaration flips correctly to an emitted local definition. `g` uses `f`, then `f` is defined; integration role is redeclaration merging for Windows import/export semantics.
