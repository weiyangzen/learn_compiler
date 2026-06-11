# Research: sources/llvm-project/llvm/lib/CodeGen/PreISelIntrinsicLowering.cpp

Source group: `group-006298-b9396a13bf40`
Grouped report: `Docs/researches/groups/group-006298-b9396a13bf40_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PreISelIntrinsicLowering.cpp`
- Purpose: module-level pre-ISel IR lowering for memory intrinsics, `load_relative`, Objective-C ARC intrinsics, VP intrinsics, selected math intrinsics, ptrauth/protected-field intrinsics, and `cond_loop`/`looptrap`.
- Important symbols/config: `MemIntrinsicExpandSizeThresholdOpt`; `PreISelIntrinsicLowering::shouldExpandMemIntrinsicWithSize`, `expandMemIntrinsicUses`, `lowerIntrinsics`; helpers `forEachCall`, `lowerLoadRelative`, `lowerObjCCall`, `expandPtrauthForEmuPAC`, `expandProtectedFieldPtr`, `expandCondLoop`, `expandLoopTrap`. Memory intrinsic expansion is guided by `TTI`, `TLI`, and `LibcallLoweringModuleAnalysisResult`.
- Dependencies/integration: uses IRBuilder-based rewrites plus utilities from `LowerMemIntrinsics`, `LowerVectorIntrinsics`, `LowerConstantIntrinsics`, `BuildLibCalls`, ObjCARC analysis, runtime libcall metadata, and target hooks from `TargetMachine`/`TargetLowering`. Both legacy and new-PM entry points are present.
- Risks/study notes: behavior is intentionally target-sensitive and mixed-mode, sometimes preserving intrinsics for later codegen/libcall lowering and sometimes expanding to loops; `memset_pattern16` materializes mergeable globals in `CMap`; ptrauth and protected-field lowering have ABI-sensitive assumptions; `forEachCall` exists to safely rewrite intrinsics while mutating use-lists.
