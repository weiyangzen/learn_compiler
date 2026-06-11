# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.h

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFormMemoryClauses.h`
Purpose: new-pass-manager declaration for the AMDGPU memory-clause formation pass.

Important symbols/configuration:
- `llvm::SIFormMemoryClausesPass : OptionalPassInfoMixin<...>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)` returns preserved analyses.

Dependencies:
- Only depends on `MachinePassManager.h`; implementation and legacy pass wiring are in the `.cpp`.

Integration role:
- Serves as the pipeline-facing wrapper for the XNACK clause-forming transform.

Risks:
- No explicit required/cleared properties are declared here; callers must rely on implementation/pipeline ordering to provide valid `LiveIntervals`.

Study notes:
- The header is intentionally thin; read the `.cpp` for all real semantics, especially the preserved-all behavior after internal LIS updates.
