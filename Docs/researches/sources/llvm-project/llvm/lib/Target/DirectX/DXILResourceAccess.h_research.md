# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceAccess.h

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILResourceAccess.h`
- Purpose: declares the function pass that replaces resource pointers with intrinsic-based accesses.
- Important symbols: `DXILResourceAccess::run(Function &, FunctionAnalysisManager &)`.
- Dependencies: pass-manager API only at the interface.
- Integration role: public entrypoint for the resource-access lowering stage.
- Risks and study notes: the function-pass granularity matters because the implementation reconstructs local control-flow indices and preserves `DominatorTreeAnalysis`.
