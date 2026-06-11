# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalize.cpp

Source group: `group-006440-3b9dd55ae405`
Grouped report: `Docs/researches/groups/group-006440-3b9dd55ae405_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankLegalize.cpp`
- Purpose: machine-function pass that repairs generic MIR after AMDGPU register bank selection when a chosen bank assignment still cannot directly select. It uses uniformity information to decide whether to keep values in SGPRs, move to VGPRs, or lower via waterfalling/splitting.
- Pipeline role: this runs after regbankselect, before instruction selection. It requires `TargetPassConfig`, `GISelCSEAnalysisWrapperPass`, and `MachineUniformityAnalysisPass`, and explicitly clears the `NoPHIs` property because waterfall expansion can introduce PHIs.
- Rule dispatch: `getRules` caches `RegBankLegalizeRules` per GPU generation, refreshing embedded references to current `ST`/`MRI`. `runOnMachineFunction` gathers all pre-isel instructions and calls `RegBankLegalizeHelper::findRuleAndApplyMapping` for each.
- Cleanup combiner: `AMDGPURegBankLegalizeCombiner` performs post-legalization fixes for awkward S1 cases:
  - eliminates some `READANYLANE` + `COPY` sequences by forwarding underlying VGPR values or rebuilding a bitcast in VGPR space
  - lowers SGPR `s1` to VCC copy via `G_AMDGPU_COPY_VCC_SCC`
  - folds `G_ANYEXT` of `G_TRUNC` back to simpler copies/unmerges/merges
- Important invariants: the final assert forbids remaining virtual registers with SGPR bank and `LLT::scalar(1)`. Comments document expected allowed residual S1 forms and why a plain divergent-to-uniform `COPY` should not survive.
- Risks/limits: pass hard-fails if any pre-isel instruction has no applicable rule; waterfall/copy cleanup assumes uniformity analysis and upstream legalization created recognizable forms; some transformations depend on virtual-register-only assumptions.
- Study notes: read this file as orchestration around `RegBankLegalizeHelper`. The most informative local logic is the S1 cleanup combiner, which documents the intended end-state after rule-based legalization.
