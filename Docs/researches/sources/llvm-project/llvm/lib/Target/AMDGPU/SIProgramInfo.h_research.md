# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.h

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.h`
- Purpose: defines `SIProgramInfo`, the shared data structure for kernel/entry-function resource usage and PM4 register fields.
- Important symbols: cached `CodeSizeInBytes`; PGM_RSRC1/2-related fields (`VGPRBlocks`, `SGPRBlocks`, `FloatMode`, `UserSGPR`, `LdsSize`, etc.); extra accounting fields like `NumVGPR`, `NumSGPR`, spills, occupancy, dynamic-call-stack, and `VCCUsed`.
- Dependencies: `CallingConv`, forward declarations for `GCNSubtarget`, `MCContext`, `MCExpr`, `MachineFunction`, plus `optional`.
- Integration role: central container passed among later AMDGPU backend stages that need both numeric policy flags and symbolic expressions for final emission.
- Risks/study notes: many members are `const MCExpr *`, so `reset()` must be called with a valid `MachineFunction` context before use if zero-expression pointers are required. Comments note that constructor defaults alone are not enough for the symbolic members.
