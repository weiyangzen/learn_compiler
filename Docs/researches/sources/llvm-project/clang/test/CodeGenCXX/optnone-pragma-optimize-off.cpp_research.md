# Research: sources/llvm-project/clang/test/CodeGenCXX/optnone-pragma-optimize-off.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/optnone-pragma-optimize-off.cpp`
Purpose: checks that `_Pragma("clang optimize off")` propagates `optnone` into synthesized lambda call operators. Important symbols: `foo` and the generated lambda `operator()`. Dependencies/integration: relies on `-O1` so the pragma effect is observable in attributes. Risks/study notes: useful example that pragmas affect implicit functions, not only named source declarations.
