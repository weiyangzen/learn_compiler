# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SafeStack.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SafeStack.h`
Declares the IR `SafeStackPass` with a stored `TargetMachine*`. Dependency is just function PM plus forward-declared `TargetMachine`. Integration role: function pass implementing the SafeStack split-stack security transformation. Study note: target dependence is explicit in the constructor, so behavior is target-sensitive even though the pass runs at IR level.
