# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.h

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitSGPRHazards.h`
- **Purpose:** Declares the NPM machine pass wrapper for SGPR hazard waits.
- **Important symbols/configuration:** `AMDGPUWaitSGPRHazardsPass::run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- **Dependencies:** Only `MachinePassManager` in the visible code.
- **Integration role:** Header hook used by target pipeline assembly.
- **Risks:** None visible in the declaration.
- **Study notes:** The actual pass algorithm is entirely private to the `.cpp`.
