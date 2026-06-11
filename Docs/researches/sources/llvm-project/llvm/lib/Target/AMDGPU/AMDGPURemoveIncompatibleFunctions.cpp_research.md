# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURemoveIncompatibleFunctions.cpp

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURemoveIncompatibleFunctions.cpp`
- Purpose: module pass that deletes functions whose requested AMDGPU features are incompatible with the current concrete GPU target.
- Important symbols:
  - `AMDGPURemoveIncompatibleFunctions::run` and `checkFunction`: main implementation. It gathers bad functions, replaces all uses with null function pointers, then erases them.
  - `FeaturesToCheck`: curated list of feature bits considered “suspicious” enough to validate explicitly.
  - `expandImpliedFeatures`: recursively expands transitive feature implications from `AMDGPUFeatureKV`.
  - `getFeatureName`, `getGPUInfo`, `reportFunctionRemoved`: feature/GPU lookup and user diagnostics via `OptimizationRemarkEmitter`.
  - New PM wrapper `AMDGPURemoveIncompatibleFunctionsPass` and legacy `ModulePass` wrapper.
- Dependencies/configuration:
  - Depends on `TargetMachine`, `GCNSubtarget`, global `AMDGPUFeatureKV`, processor descriptions from `GCNSubtarget`, and LLVM IR/pass infrastructure.
  - Explicitly requires an AMDGCN triple and skips `generic*` CPUs to avoid interfering with tests.
- Integration role:
  - A target-sanitization pass: it strips code paths compiled with feature attributes that the actual selected GPU cannot support.
  - The wavefront-size checks are handled partly outside the implied-feature bitset logic because some generations support both modes without encoding both as regular features.
- Risks:
  - Replacing uses with null is safe only if later consumers tolerate removed callees; indirect-call-heavy IR could become semantically odd if not expected.
  - Feature validation is intentionally partial: only `FeaturesToCheck` plus wavefront-size cases are examined.
  - Unknown processors quietly skip removal, favoring permissiveness over strict enforcement.
- Study notes:
  - The core logic is “subtarget says function has feature X” vs “processor’s implied feature closure contains X”.
  - The pass is conservative about generic/unknown GPUs and aggressive once incompatibility is detected.
