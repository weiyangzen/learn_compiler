# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombine.td

Source group: `group-006431-b65bf9aab370`
Grouped report: `Docs/researches/groups/group-006431-b65bf9aab370_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCombine.td`
Purpose: TableGen definition of AMDGPU GlobalISel combine rules and combiner group composition across pre-legalizer, post-legalizer, and regbank stages.  
Key symbols/config: match-data defs (`fmin_fmax_legacy_matchdata`, `med3_matchdata`, etc.), individual `GICombineRule`s such as `rcp_sqrt_to_rsq`, `foldable_fneg`, `combine_fmul_with_select_to_fldexp`, mask/shift canonicalizations, and combiner groups `AMDGPUPreLegalizerCombiner`, `AMDGPUPostLegalizerCombiner`, `AMDGPURegBankCombiner`.  
Dependencies/integration: imports generic GlobalISel combine definitions and binds to C++ helper hooks like `matchFoldableFneg`, `applyMed3`, `Helper.applyBuildFn`, plus subtarget predicates such as `HasFminFmaxLegacy`, `Has16BitInsts`, `NotHasMed3_16`.  
Risks/study notes: rule ordering matters because these groups interleave generic and AMDGPU-specific combines; study alongside `AMDGPUCombinerHelper.cpp` to see actual legality/profitability logic behind TableGen pattern names.
