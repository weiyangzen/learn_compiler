# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerVGPREncoding.cpp

Source group: `group-006438-ba897a616267`
Grouped report: `Docs/researches/groups/group-006438-ba897a616267_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerVGPREncoding.cpp`
- Purpose: late machine pass for gfx1250-class targets with 1024 addressable VGPRs; it scans machine instructions, computes required high VGPR MSBs per operand role, and inserts/updates `S_SET_VGPR_MSB` so physical encodings above `v255` are interpreted correctly.
- Key symbols/deps/integration: `AMDGPULowerVGPREncoding::run`, `setMode`, `computeMode`, `handleClause`, `handleCoissue`, `handleSetregMode`, `updateSetregModeImm`; depends on `GCNSubtarget`, `SIInstrInfo`, register classes/indexing, AMDGPU operand tables, clause semantics, and a hardware-specific hazard around `S_SETREG_IMM32_B32(MODE)` immediately followed by `S_SET_VGPR_MSB`.
- Risks/study notes: pass correctness is extremely pipeline-order sensitive, assumes default-zero MSBs at non-fallthrough block entries for readability/ABI reasons, mutates/discards clause structure and wait instructions, and has subtle stateful behavior (`MostRecentModeSet`, `XCntIsZero`) that warrants targeted MIR regression study.
