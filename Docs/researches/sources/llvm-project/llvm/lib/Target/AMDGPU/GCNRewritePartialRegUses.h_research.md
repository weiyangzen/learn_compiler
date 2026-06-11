# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRewritePartialRegUses.h

Source group: `group-006450-f7fad8adcaf4`
Grouped report: `Docs/researches/groups/group-006450-f7fad8adcaf4_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNRewritePartialRegUses.h`
- Purpose: declares the new-pass-manager wrapper for the partial-register-use rewrite pass.
- Important symbols: `GCNRewritePartialRegUsesPass::run(MachineFunction &, MachineFunctionAnalysisManager &)` is the only public entry point in this header.
- Dependencies: only includes `MachinePassManager.h`; implementation details live entirely in the `.cpp`.
- Integration role: this is the minimal public surface needed to schedule the pass in modern LLVM pass pipelines while keeping the transformation logic private to the implementation file.
- Risks: none visible in the header itself; the main constraint is that callers only see a very thin API and must rely on implementation behavior for preservation details.
- Study notes: this file is intentionally small; the interesting behavior is entirely in the `.cpp`.
