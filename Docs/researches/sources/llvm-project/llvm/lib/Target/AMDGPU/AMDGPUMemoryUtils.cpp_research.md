# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.cpp`
- Purpose: shared AMDGPU memory/LDS utilities for alignment, LDS classification, LDS-use discovery across call graphs, attribute stripping on reachable functions, and MemorySSA-based clobber reasoning.
- Key symbols/deps/integration: `getAlign`, `isNamedBarrier`, `isDynamicLDS`, `isLDSVariableToLower`, `eliminateConstantExprUsesOfLDSFromAllInstructions`, `getUsesOfLDSByFunction`, `getTransitiveUsesOfLDS`, `removeFnAttrFromReachable`, `isReallyAClobber`, `isClobberedInFunction`; depends on `CallGraph`, `MemorySSA`, AA, constant-user conversion, and AMDGPU barrier intrinsics.
- Risks/study notes: LDS-use analysis assumes worst case for unknown/escaped calls, rejects mixed absolute/non-absolute LDS globals, and named barriers are treated specially and filtered from some maps; these utilities underpin `AMDGPULowerModuleLDSPass`, so mistakes here propagate widely.
