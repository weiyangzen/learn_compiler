# Research: sources/llvm-project/clang/test/CodeGen/thinlto-loop-vectorize-pm.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thinlto-loop-vectorize-pm.c`
Purpose: verifies that loop-vectorize and interleave options propagate through the ThinLTO backend. `foo` is a simple store loop; the key knobs are `-vectorize-loops` plus `-mllvm` overrides, and the main risk is option precedence or opt-level gating being lost after ThinLTO handoff.
