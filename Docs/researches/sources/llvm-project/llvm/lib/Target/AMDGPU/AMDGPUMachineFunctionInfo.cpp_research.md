# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUMachineFunctionInfo.cpp`
- Purpose: per-function storage for explicit kernarg sizing, LDS/GDS allocation state, dynamic LDS usage, entry-function traits, named-barrier counting, and several AMDGPU function attributes.
- Key symbols/deps/integration: constructor parses attributes like `"amdgpu-memory-bound"`, `"amdgpu-wave-limiter"`, `"amdgpu-gds-size"`, `"amdgpu-lds-size"`; key methods are `allocateLDSGlobal`, `getLDSKernelIdMetadata`, `getLDSAbsoluteAddress`, and `setDynLDSAlign`. It depends on `AMDGPUMemoryUtils`, `AMDGPUBaseInfo`, subtarget kernarg sizing, and metadata emitted by LDS lowering.
- Risks/study notes: absolute LDS address handling is guarded by fatal checks, dynamic LDS alignment assumes no later LDS allocation conflicts, and correctness depends on metadata/name conventions established earlier in the IR pipeline.
