# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibCalls.cpp

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULibCalls.cpp`

- Purpose: AMDGPU IR-level libcall simplification and replacement pass. It folds known math calls, rewrites selected libcalls to LLVM intrinsics, expands fast-math pow/rootn families, canonicalizes pipe builtins, and optionally swaps calls to `native_*` variants.
- Important symbols/config: hidden CLI flags `amdgpu-prelink` and `amdgpu-use-native`; class `AMDGPULibCalls`; table-driven constant-folding via `TableEntry`, `getOptTable`, and `TDOFold`; pow machinery via `fold_pow`, `fold_rootn`, `expandFastPow`, `emitPowFixup`; pass entrypoints `AMDGPUSimplifyLibCallsPass::run` and `AMDGPUUseNativeCallsPass::run`.
- Dependencies: `AMDGPULibFunc` for parsing/mangling/lookup, `SimplifyQuery` with `TargetLibraryAnalysis`/`AssumptionAnalysis`/`DominatorTreeAnalysis`, `ValueTracking`, `IRBuilder`, `IntrinsicsAMDGPU`, and host `<cmath>` for constant evaluation.
- Integration role: sits in LLVM IR optimization space before instruction selection. It bridges OpenCL/AMDGPU libcall conventions to either more canonical LLVM intrinsics or AMD-specific faster library entrypoints, preserving call-site fast-math information where possible.
- Risks: constant evaluation uses host math routines, so correctness is intentionally restricted by fast-math checks; several transforms explicitly refuse strict FP or minsize contexts; signature compatibility is revalidated before rewrites; fast pow handling has many special cases and mixes semantic preservation with aggressive `approxFunc`-gated expansion.
- Study notes: read in this order: `fold`, `shouldReplaceLibcallWithIntrinsic`, table-driven folding, pow/rootn folding, `fold_sincos`, then `evaluateCall`. That gives the actual decision tree the pass follows.
