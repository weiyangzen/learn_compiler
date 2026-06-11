# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURemoveIncompatibleFunctions.h

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURemoveIncompatibleFunctions.h`
- Purpose: declaration for the new-pass-manager wrapper around incompatible-function removal.
- Important symbols:
  - `AMDGPURemoveIncompatibleFunctionsPass : OptionalPassInfoMixin<...>`.
  - Constructor stores a `TargetMachine` pointer; `run(Module &, ModuleAnalysisManager &)`.
- Dependencies:
  - Only needs `PassManager.h` and `TargetMachine.h`.
- Integration role:
  - Thin public entry point for pipeline construction; implementation details stay in the `.cpp`.
- Risks:
  - Minimal, but correctness depends on always supplying a live `TargetMachine`.
- Study notes:
  - This header is intentionally small; the real behavior is entirely in the `.cpp` helper class.
