# Research: sources/llvm-project/clang/test/Driver/modules-driver-dep-graph.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/modules-driver-dep-graph.cpp`
- Purpose: checks full dependency graph printing for a mixed graph without system inputs.
- Important symbols/configuration: graph contains Clang modules (`root`, `direct1`, `direct2`, `transitive1`, `transitive2`) and named modules (`A`, `A:B`, `A:C`, `B`) plus `main.cpp`. Checks node labeling and exact edge structure.
- Dependencies/integration: requires `-fmodules`, `-fmodules-driver`, and a modulemap; explicitly expects a remark that standard modules manifest was not found.
- Risks/study notes: hashes for Clang-module nodes are part of the graph identity, while named modules use filename/module-name/triple identities.
