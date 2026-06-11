# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILOpLowering.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILOpLowering.cpp`
- Purpose: implements the main intrinsic-to-DXIL-op lowering pass via `OpLowerer`, replacing LLVM/DX-specific intrinsics with `dx.op` calls and cleaning temporary artifacts.
- Important symbols: `replaceFunction`, `replaceFunctionWithOp`, `replaceNamedStructUses`, `replaceResRetUses`, `cleanupHandleCasts`, `cleanupNonUniformResourceIndexCalls`, `lowerHandleFromBinding`, `lowerTypedBufferLoad`, `lowerRawBufferLoad`, `lowerBufferStore`, `lowerCtpopToCountBits`, `lowerLifetimeIntrinsic`, and `lowerIsFPClass`.
- Dependencies: consumes `DXILResourceAnalysis`, `DXILResourceTypeAnalysis`, and `DXILMetadataAnalysis`; relies heavily on `DXILOpBuilder`, `DXILOperation.inc`, `IntrinsicsDirectX`, `DXILRootSignature`, and `DXILShaderFlags`.
- Integration role: sits after resource analyses and after/around resource-pointer lowering, converting frontend/midend intrinsic forms into the actual DXIL op surface expected by later metadata translation and writing.
- Risks: many paths assume post-scalarization and very specific IR shapes (`extractvalue`, `insertelement`, paired temporary handle casts, constant/poison conventions for raw buffers); malformed or less-canonical IR triggers diagnostics/asserts rather than recovery.
- Study notes: version gates matter a lot (`CreateHandle` vs `CreateHandleFromBinding`/`AnnotateHandle`, `RawBufferLoad/Store` availability, lifetime lowering before validator 1.6); the pass preserves resource/metadata analyses only when cleanup fully succeeds, so its temporary-cast discipline is essential.
