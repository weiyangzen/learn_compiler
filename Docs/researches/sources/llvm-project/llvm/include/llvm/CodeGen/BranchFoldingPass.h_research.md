# Research: sources/llvm-project/llvm/include/llvm/CodeGen/BranchFoldingPass.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/BranchFoldingPass.h`
- Purpose: declares the MIR `BranchFolderPass`, a new-pass-manager machine pass for branch folding/tail merging.
- Important symbols: `BranchFolderPass`, constructor flag `EnableTailMerge`, `run`, and `getRequiredProperties()` requiring `MachineFunctionProperties().setNoPHIs()`.
- Dependencies: `MachinePassManager.h` only; implementation details live elsewhere.
- Integration role: pass manager entry point for CFG simplification after PHIs are removed; the explicit property requirement documents its legal insertion point in the machine pipeline.
- Risks: this header exposes only one tuning knob, so behavior is mostly opaque here; callers must respect the no-PHI precondition.
- Study notes: useful as pipeline metadata rather than algorithm description.
