# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Layer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Layer.h`
- Purpose: defines ORC’s abstract IR/object layer interfaces and their basic `MaterializationUnit` wrappers.
- Important symbols: `IRMaterializationUnit`, `IRLayer`, `BasicIRLayerMaterializationUnit`, `ObjectLayer`, `BasicObjectLayerMaterializationUnit`. `IRLayer` exposes `setCloneToNewContextOnEmit`, which is key for concurrency.
- Dependencies / integration: sits above `Core`, `Mangling`, `ThreadSafeModule`, and `MemoryBuffer`. Nearly every ORC pipeline component implements or composes one of these layer interfaces.
- Risks / study notes: discard/materialize behavior is central: upper layers may provide only partial symbol responsibility, and discard mutates symbol flags / init symbol state. Context-cloning is opt-in and directly affects thread-safety/perf tradeoffs.
