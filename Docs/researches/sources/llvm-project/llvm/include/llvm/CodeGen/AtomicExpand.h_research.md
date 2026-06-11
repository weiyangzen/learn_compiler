# Research: sources/llvm-project/llvm/include/llvm/CodeGen/AtomicExpand.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/AtomicExpand.h`
- Purpose: declares the new-pass-manager pass that lowers/expands atomic IR operations according to target requirements.
- Important symbols: `AtomicExpandPass` storing `const TargetMachine *TM`; `run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: minimal API surface, but clearly depends on target-specific lowering policy through `TargetMachine`.
- Risks/study notes: header is intentionally thin; meaningful behavior is entirely in implementation and target hooks.
