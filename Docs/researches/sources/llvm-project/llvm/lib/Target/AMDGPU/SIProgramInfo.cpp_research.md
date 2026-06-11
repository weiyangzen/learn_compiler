# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIProgramInfo.cpp`
- Purpose: computes and caches machine-function program-resource metadata and encodes it into MC expressions for AMDGPU PGM_RSRC registers.
- Important symbols: `reset()` zero-initializes both scalar fields and many `MCExpr*` members using `MCConstantExpr(0)`; `getComputePGMRSrc1Reg()`, `getPGMRSrc1Reg()`, `getComputePGMRSrc2Reg()` assemble raw bitfields; `MaskShift()` combines symbolic fields; `getFunctionCodeSize()` caches code size by summing non-meta instruction sizes with block alignment.
- Dependencies: `GCNSubtarget`, `SIDefines.h` bitfield macros like `S_00B848_*`, `AMDGPUBaseInfo` feature helpers, `MCExpr`/`MCBinaryExpr`/`MCConstantExpr`.
- Integration role: bridges backend resource accounting with final assembler/emitter encoding, keeping symbolic `MCExpr` support instead of forcing everything to constants.
- Risks/study notes: register-field packing differs between compute and graphics calling conventions and by subtarget features such as DX10 clamp/IEEE mode, RR_WG mode, and max user-SGPR count. `getFunctionCodeSize()` explicitly notes it does not account for multiple functions.
