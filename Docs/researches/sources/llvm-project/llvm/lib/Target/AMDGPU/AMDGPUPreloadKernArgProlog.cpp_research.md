# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernArgProlog.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernArgProlog.cpp`
Purpose: late machine pass that inserts a firmware-compatibility prologue to synthesize preloaded kernel-argument SGPR contents on hardware lacking native kernarg-preload support.

Important symbols/configuration:
- `AMDGPUPreloadKernArgProlog::run` gates on `ST.needsKernArgPreloadProlog()` and `SIMachineFunctionInfo::getNumKernargPreloadedSGPRs()`.
- `createBackCompatBlock` inserts a new leading MBB, emits SGPR loads from the kernarg segment pointer, waits with `S_WAITCNT`, branches to the original entry, then inserts a 256-byte-aligned padding block.
- `getLoadParameters` chooses the largest aligned SGPR load form (`DWORDX8`, `DWORDX4`, `DWORDX2`, fallback single dword).
- `addBackCompatLoads` emits sequential `S_LOAD_*_IMM` instructions into the preloaded SGPR range.

Dependencies/integration:
- Uses machine-level AMDGPU subtarget info, `SIMachineFunctionInfo`, target parser waitcnt encoding helpers, and machine CFG manipulation.
- Exposed via both legacy and new PM passes.

Risks:
- Correctness depends on exact user-SGPR layout from `SIMachineFunctionInfo`; the pass assumes kernarg segment pointer live-in is present.
- The padding/alternate-entry contract is firmware-specific and must run very late, as the file comment stresses.
- `KernArgPreloadSGPR.asMCReg() + Config.Size` assumes contiguous physical numbering for the preload register span.

Study notes:
- This pass complements the IR-level preload-marking pass: one chooses arguments/register allocation, this one materializes compatibility loads when firmware cannot.
