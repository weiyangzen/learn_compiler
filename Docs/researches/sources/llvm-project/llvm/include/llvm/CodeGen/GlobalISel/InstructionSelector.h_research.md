# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelector.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/InstructionSelector.h`
- Purpose: declares the target-facing selector interface and ties it to the generic match-table executor.
- Important symbols/configuration: `InstructionSelector` derives from `GIMatchTableExecutor`; core virtual `select(MachineInstr &)` must produce only target-specific instructions; exposes `MORE` for optimization remarks and `AllObservers` for mutation notifications.
- Dependencies: directly depends on `GIMatchTableExecutor` and forward-declared `GISelObserverWrapper`.
- Integration role: this is the per-target implementation hook used by the `InstructionSelect` pass; generated match tables and custom renderers/predicates are expected to live behind subclasses of this API.
- Risks: comments explicitly say instruction-select observers do not receive `changingInstr/changedInstr`; clients depending on fine-grained mutation tracking during selection must account for that limitation.
- Study notes: because it inherits the match-table executor, selector implementations can mix generated matcher tables with custom C++ logic in one abstraction.
