# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGAddressAnalysis.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SelectionDAGAddressAnalysis.h`

- Purpose: declares `BaseIndexOffset`, a helper for decomposing SelectionDAG memory addresses into base/index/offset form and reasoning about aliasing/containment.
- Important symbols: `BaseIndexOffset` fields `Base`, `Index`, optional `Offset`, and `IsIndexSignExt`; static helpers `match` and `computeAliasing`; relation checks `equalBaseIndex` and `contains`.
- Key design point: comments emphasize that sign-extension placement matters, so the struct explicitly records whether index computation involved sign extension instead of collapsing everything into a plain affine form.
- Dependencies: `MemoryLocation`, `SelectionDAGNodes`, forward-declared `SelectionDAG`.
- Integration role: supports DAG-level memory reasoning for optimizations or combines that need to compare addresses without full alias analysis.
- Risks: analysis is deliberately syntactic/structural and only as strong as `match()` can parse. Optional offsets mean some queries cannot prove anything even when addresses are related.
- Study notes: the illustrative comment examples are important; they show why `IsIndexSignExt` is part of the model rather than derivable from simplified operands.
