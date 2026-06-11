# Research: sources/llvm-project/clang/lib/CodeGen/CGHLSLBuiltins.cpp

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGHLSLBuiltins.cpp`
- Purpose: central HLSL builtin lowering switch. It translates Clang builtin IDs into LLVM IR or target intrinsics for DXIL/SPIR-V, plus a few generic IR constructions.
- Important symbols: helper routines for special cases (`handleAsDoubleBuiltin`, `handleHlslClip`, `handleHlslSplitdouble`, `handleHlslWaveActiveBallot`, `handleElementwiseF16ToF32`, `handleElementwiseF32ToF16`, `emitGetDimensions`, `getSpecConstantFunctionName`); the main dispatcher is `CodeGenFunction::EmitHLSLBuiltinExpr`.
- Dependencies/integration: heavily depends on `CGHLSLRuntime` intrinsic getters, `CodeGenFunction` expression emitters, `llvm::MatrixBuilder` for matrix multiply/transpose, `HLSLOutArgExpr` writeback handling, AST mangling APIs for SPIR-V spec constant stubs, and `Triple` checks for DXIL vs SPIR-V behavior.
- Risks: most paths are guarded by `assert`/`llvm_unreachable`, so type mismatches or unsupported targets fail hard in debug builds; several builtins require manual type repair because HLSL uses variadic signatures and C promotions (`clamp`, `LOD`, compare values); DXIL/SPIR-V semantics diverge for ballot, clip/discard, gather-cmp, half packing, and spec constants.
- Study notes: resource builtins form a large family here (`sample*`, `load*`, `gather*`, `getdimensions*`, handle creation); wave ops are split between runtime-selected intrinsics and direct target checks; row-major matrix support is implemented by explicit pre/post transforms around `MatrixBuilder` intrinsics.
