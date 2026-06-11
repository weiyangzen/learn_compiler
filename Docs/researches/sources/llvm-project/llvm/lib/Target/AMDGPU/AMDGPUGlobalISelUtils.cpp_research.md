# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.cpp

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUGlobalISelUtils.cpp`
Purpose: Miscellaneous GlobalISel utilities for AMDGPU: base+offset extraction, intrinsic lane-mask identification, and scalable “read lane” builders.  
Key symbols/config: `getBaseWithConstantOffset`, `IntrinsicLaneMaskAnalyzer::{initLaneMaskIntrinsics,isS32S64LaneMask}`, templated `buildReadLane` helpers, and public `buildReadAnyLane` / `buildReadFirstLane`.  
Dependencies/integration: uses MIR pattern matching, value tracking, register-bank info, AMDGPU-specific generic opcodes/intrinsics, and is shared by divergence lowering / GISel transforms needing SGPR reads from VGPR sources.  
Risks/study notes: `getBaseWithConstantOffset` is intentionally conservative around `nuw` and pointer-int casts; read-lane helpers split non-32-bit values into legal chunks before merging back, so type decomposition rules matter for correctness.
