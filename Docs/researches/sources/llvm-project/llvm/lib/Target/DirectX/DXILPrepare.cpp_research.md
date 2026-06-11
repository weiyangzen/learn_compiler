# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILPrepare.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILPrepare.cpp`
- Purpose: rewrites modern LLVM IR into a form compatible with the older LLVM-3.7-era DXIL bitcode/validator expectations, especially around attributes, debug values, and pointer typing artifacts.
- Important symbols: `isValidForDXIL`, `collectDeadStringAttrs`, `removeStringFunctionAttributes`, `DXILPrepareModule::maybeGenerateBitcast`, and `runOnModule`.
- Dependencies: uses `PointerTypeAnalysis` from `DirectXIRPasses`, `DXILMetadataAnalysis` for validator-version policy, and IR mutation utilities.
- Integration role: normalization/preparation pass before encoding, stripping unsupported attributes and inserting no-op pointer bitcasts so legacy-style value enumeration/typing assumptions still hold.
- Risks: pointer-type recovery is heuristic and shape-sensitive, especially through `ConstantExpr` GEP chains and alloca/global array cases; the pass always returns `true`, so it reports modification even when only minimal cleanup happened.
- Study notes: validator version `0.0` is treated as experimental mode that preserves `exp-*` string attributes; the bitcast insertion is specifically justified by the DXIL writer’s instruction-ID reservation behavior.
