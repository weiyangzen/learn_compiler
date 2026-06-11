# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalMergeFunctions.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalMergeFunctions.cpp`
- Purpose: module pass that merges structurally identical functions by parameterizing differing constant operands, turning originals into thunks that call a synthesized merged body.
- Main symbols: `isEligibleFunction`, `ignoreOp`, `GlobalMergeFunc::analyze`, `merge`, `createMergedFunction`, `createThunk`, `computeParamInfo`, `checkConstHashCompatible`, and wrapper/new-PM pass entrypoints.
- Eligibility and hashing: rejects declarations, `NoMerge`, `AlwaysInline`, `available_externally`, varargs, `SwiftTail`, unnamed functions, and any function containing `musttail`. Uses `StructuralHashWithDifferences(Func, ignoreOp)` so selected constant operands in loads/stores/calls/invokes can vary.
- Operand parameterization rules: `canParameterizeCallOperand` blocks inline asm, intrinsics, `objc_msgSend$*`, `__dtrace*`, signed callees with `ptrauth` bundles, and ARC attached-call bundle targets. Only safe constant operands become merge parameters.
- Cross-module integration: optional CGData flow via `CodeGenData`, `CodeGenDataWriter`, `StableFunctionMap`, and `ModuleSummaryAnalysis`; `initializeMergerMode` chooses local-only analysis, building hash data into a custom section, or consuming prior stable-function maps.
- Merge mechanics: `createMergedFunction` clones signature plus appended constant parameter types, moves the original body with `splice`, rewrites original args/constants to new args, forces internal linkage and `NoInline`, and preserves attributes/subprogram/entry count. `createThunk` rebuilds the original as a tail-calling wrapper with constant arguments embedded.
- Compatibility checks: hash matching is relaxed by `checkConstHashCompatible`, which preserves equality patterns across operand positions rather than absolute operand hashes; `checkConstLocationCompatible` additionally requires same constant object and hash within each parameter group for a current function.
- Risks: merging changes linkage/inlining behavior, adds thunks and parameter casts, and depends on stable instruction indexing; compatibility checks are intentionally permissive for cross-build hash drift but still assume structurally aligned instruction streams.
