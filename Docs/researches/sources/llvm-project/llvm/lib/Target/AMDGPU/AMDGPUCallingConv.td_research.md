# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallingConv.td

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallingConv.td`
Purpose: TableGen source for AMDGPU calling conventions and callee-saved register masks across shader, gfx, leaf-function, and chain-preserve cases.  
Key symbols/config: helper predicates `CCIfNotInReg`, `CCIfExtend`, `CCIfOrigTypeShaderCCIsSGPR`; calling conv defs such as `CC_SI_Gfx`, `CC_SI_SHADER`, `CC_AMDGPU_Func`, `RetCC_*`; CSR/regmask defs including `CSR_AMDGPU_*`, `AMDGPU_All*`.  
Dependencies/integration: relies on LLVM calling-convention TableGen primitives, AMDGPU register names (`SGPR*`, `VGPR*`, `AGPR*`), subtarget generation checks, and drives backend ABI lowering / register-mask emission.  
Risks/study notes: register reservations are encoded by explicit gaps/ranges, so off-by-one edits are ABI-sensitive; shader return logic treats some integer-like returns as SGPR-eligible based on original scalar type, while most values otherwise route through VGPRs.
