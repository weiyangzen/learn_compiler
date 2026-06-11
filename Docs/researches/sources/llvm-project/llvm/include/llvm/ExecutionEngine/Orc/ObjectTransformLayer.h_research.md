# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectTransformLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ObjectTransformLayer.h`
- Purpose: object-layer analogue of `IRTransformLayer`, allowing object buffers to be rewritten before emission to a base layer.
- Important symbols: `TransformFunction`, constructor, `emit`, `setTransform`.
- Dependencies / integration: composes above an `ObjectLayer` and is exposed by `LLJIT` as the object transformation stage.
- Risks / study notes: transform is optional; absent transform likely forwards directly. Since the transform returns a new `MemoryBuffer`, ownership and identifier preservation are transform responsibilities.
