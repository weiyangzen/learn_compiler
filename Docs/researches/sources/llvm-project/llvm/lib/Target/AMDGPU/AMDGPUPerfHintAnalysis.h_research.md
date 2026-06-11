# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPerfHintAnalysis.h

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPerfHintAnalysis.h`
Purpose: declares the performance-hint analysis state and new-PM wrapper.

Important symbols/configuration:
- `FuncInfo` stores `MemInstCost`, `InstCost`, `IAMInstCost`, `LSMInstCost`, and `HasDenseGlobalMemAcc`.
- `FuncInfoMap` is `ValueMap<const Function *, FuncInfo>`.
- Public queries: `isMemoryBound` and `needsWaveLimiter`.
- Supports both `runOnSCC` for old PM and `run` for new PM.
- `AMDGPUPerfHintAnalysisPass` owns the implementation object and target machine reference.

Dependencies/integration:
- IR pass-manager header plus call-graph support.
- Consumed by the pass registry as a module pass.

Risks:
- `FuncInfo` has no explicit protection against zero `InstCost`; cpp code assumes nonzero after visiting a function.
- Analysis object is stateful across SCC processing, by design.

Study notes:
- Header shows the analysis is advisory rather than transformational except for attribute emission in the pass wrapper.
