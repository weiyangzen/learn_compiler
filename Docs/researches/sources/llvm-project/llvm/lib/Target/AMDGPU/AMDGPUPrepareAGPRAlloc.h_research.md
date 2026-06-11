# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrepareAGPRAlloc.h

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPrepareAGPRAlloc.h`
Purpose: declares the new-PM wrapper for the AGPR-allocation preparation pass.

Important symbols/configuration:
- `AMDGPUPrepareAGPRAllocPass::run(MachineFunction&, MachineFunctionAnalysisManager&)`.

Dependencies/integration:
- Machine pass manager only.

Risks:
- No public knobs; all behavior is implementation/subtarget driven.

Study notes:
- Tiny header, with the real value entirely in the opcode-rewriting cpp.
