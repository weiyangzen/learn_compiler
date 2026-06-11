# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.h

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMemoryUtils.h`
- Purpose: declares AMDGPU memory/LDS utility APIs and shared map types.
- Key symbols/deps/integration: `FunctionVariableMap`, `VariableFunctionMap`, `LDSUsesInfoTy`, and declarations for LDS classification, call-graph use collection, reachable-attribute stripping, and MemorySSA clobber checks.
- Risks/study notes: the header exposes the conceptual boundary between LDS discovery/lowering support and the main lowering passes; understanding these typedefs and `LDSUsesInfoTy` is useful before reading the large LDS pass.
