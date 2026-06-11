# Research: sources/llvm-project/llvm/lib/CodeGen/LiveStacks.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveStacks.cpp`
- Purpose: analysis container for live intervals of stack slots rather than registers.
- Important symbols/configuration: `LiveStacks::init`, `releaseMemory`, `getOrCreateInterval`, legacy/new PM wrappers, `print`.
- Dependencies: `SlotIndexes` pass registration is preserved/required in the legacy wrapper, but this implementation itself currently does not compute stack-slot liveness; it mostly stores intervals and associated register classes.
- Integration role: bookkeeping object used by register allocators/spillers that populate stack-slot intervals elsewhere.
- Risks: comments explicitly say “No analysis is being done right now.” Consumers must not assume this pass computes intervals automatically.
- Study notes: the main active behavior is `getOrCreateInterval`, which merges register-class info via `TRI->getCommonSubClass`.
