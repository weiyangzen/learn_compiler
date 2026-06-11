# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILIntrinsicExpansion.cpp`
- Purpose: expands LLVM/DX intrinsics that do not map 1:1 onto DXIL opcodes into DXIL-friendly IR sequences.
- Important symbols: `isIntrinsicExpansion`, `expandIntrinsic`, and many helpers such as `expand16BitIsInf/NaN/Finite/Normal`, `expandBufferLoadIntrinsic`, `expandBufferStoreIntrinsic`, `expandMatrixMultiply`, `expandMatrixTranspose`, `expandClampIntrinsic`, `expandCrossIntrinsic`.
- Dependencies: LLVM IR builders, DirectX intrinsics, matrix support, triple DXIL-version queries, numeric constants.
- Integration role: major legalization/lowering stage before DXIL op lowering/encoding; normalizes unsupported intrinsics, older-version fpclass behavior, 64-bit buffer access patterns, math helpers, and matrix ops.
- Version/stage sensitivity: f16 `isinf/isnan/isfinite/isnormal` expansions are only for DXIL < 1.9; raw-buffer 64-bit expansion depends on DXIL version; some buffer operations split/merge 64-bit data through `dx_asdouble`/`dx_splitdouble`.
- Risks/study notes: pass always returns `true` from `expansionIntrinsics` once it iterates, so preserved-analysis reporting is conservative; several helpers call `reportFatalUsageError`/`llvm_unreachable` on unsupported shapes, making upstream IR validity important.
