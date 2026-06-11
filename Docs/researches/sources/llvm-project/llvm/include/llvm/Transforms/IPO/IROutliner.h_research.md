# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/IROutliner.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/IROutliner.h`
- Purpose: declares the IR outliner that detects structurally similar IR regions, extracts them, and deduplicates them into shared outlined functions for code-size reduction.
- Important symbols: `OutlinableRegion` and large `IROutliner` class; region state tracks extracted inputs/outputs, remapped args, PHI/output blocks, extraction objects, block splits, and parent group membership. `InstructionAllowed` encodes which instructions are eligible.
- Dependencies/integration: tightly coupled to `IRSimilarityIdentifier`, `CodeExtractor`, `TargetTransformInfo`, `OptimizationRemarkEmitter`, and custom allocators for extracted structures.
- Risks/study notes: this header exposes a lot of constraints: branches, intrinsics, indirect calls, musttail, EH, allocas, `freeze`, and `nomerge` can all block outlining. The custom eligibility visitor is the fastest study entry because it reveals what the implementation deliberately refuses to outline.
