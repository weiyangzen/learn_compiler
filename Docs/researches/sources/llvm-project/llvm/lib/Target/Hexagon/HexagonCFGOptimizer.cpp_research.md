# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCFGOptimizer.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCFGOptimizer.cpp`
- Purpose: simple post-RA CFG peephole pass that inverts conditional branches to remove an intermediate unconditional-jump block.
- Important symbols/config:
  - `MachineFunctionProperties().setNoVRegs()` requires register allocation to be finished.
  - Helpers `IsConditionalBranch`, `IsUnconditionalJump`, `InvertAndChangeJumpTarget`, and `isOnFallThroughPath`.
  - Handles two shapes:
    - Case 1: branch-over-fallthrough-to-unconditional-jump.
    - Case 2: similar, but jump-around target itself ends with a jump to the same final block and may be moved.
- Dependencies:
  - Uses only machine CFG and target instruction descriptors; depends on `Hexagon` opcodes and `TargetInstrInfo`.
- Integration role:
  - Pure CFG/layout cleanup; it updates successor lists, erases the unconditional jump in the middle block, may reorder blocks, and repairs live-in lists for the new fallthrough block.
- Risks:
  - Opcode inversion only handles a subset (`jumpt/jumpf`, `jumptnewpt/jumpfnewpt`); other conditional forms are ignored or would hit `llvm_unreachable`.
  - The pass always returns `true`, even if no transformation ran.
  - Comments acknowledge unsupported odd cases where successor/layout relationships do not match the expected pattern.
- Study notes:
  - Live-in repair at the end is important: the transformation is not just control-flow editing; it preserves scheduler-visible physical-register liveness metadata.
