# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMacroFusion.h`
- Purpose: declares the AMDGPU macro-fusion DAG mutation factory.
- Key symbols/deps/integration: `createAMDGPUMacroFusionDAGMutation()` and the note that target-machine scheduler setup must install it explicitly.
- Risks/study notes: no behavior here unless pipeline wiring adds the mutation.
