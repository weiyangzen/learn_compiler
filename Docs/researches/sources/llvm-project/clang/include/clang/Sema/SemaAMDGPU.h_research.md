# Research: sources/llvm-project/clang/include/clang/Sema/SemaAMDGPU.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaAMDGPU.h`
- Purpose: target-specific semantic analysis front-end for AMDGPU builtins and attributes, layered on `SemaBase`.
- Important symbols: `CheckAMDGCNBuiltinFunctionCall`, atomic-order validators, DPP/coop atomic checks, attribute creators/adders for `amdgpu_flat_work_group_size`, `amdgpu_waves_per_eu`, `amdgpu_max_num_work_groups`, and predicate expansion helpers like `ExpandAMDGPUPredicateBuiltIn`.
- State/dependencies: keeps `ExpandedPredicates` and `PotentiallyUnguardedBuiltinUsers` in `llvm::SmallPtrSet`; depends on Clang AST decl/expr nodes plus parsed attribute plumbing.
- Integration/risk/study notes: this header shows Sema tracks both correctness and UX diagnostics for AMDGPU feature guards; mutable per-Sema sets mean correctness depends on consistent expression/function identity and on later diagnostic passes calling `DiagnoseUnguardedBuiltinUsage`.
