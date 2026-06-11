# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals2.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/routine-globals2.cpp`
Purpose: more global routine attachment cases, mixing repeated forward declarations, duplicated pragmas, redeclarations, and later definitions. Important symbols: `GlobalFunc4`..`GlobalFunc7`, `force_emit`; checks ensure each declaration-associated pragma contributes to final `acc.routine_info`. Dependencies/integration: stresses delayed declaration merging in Sema/CodeGen before CIR emission. Risks/study notes: especially useful for understanding whether pragmas on declarations are replayed onto the eventual definition.
