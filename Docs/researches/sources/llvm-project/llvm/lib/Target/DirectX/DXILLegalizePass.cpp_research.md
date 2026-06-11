# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILLegalizePass.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILLegalizePass.cpp`
- Purpose: function-level DXIL IR legalizer that runs a staged pipeline of small canonicalization fixes.
- Important symbols: `DXILLegalizationPipeline`, stage functions `upcastI8AllocasAndUses`, `fixI8UseChain`, `legalizeGetHighLowi64Bytes`, `legalizeFreeze`, `updateFnegToFsub`, `downcastI64toI32InsertExtractElements`, `legalizeScalarLoadStoreOnArrays`, `resolveUnreachableSwitchDefault`.
- Transformation themes: eliminate illegal/awkward `i8` memory use-chains by widening; replace `freeze` with passthrough; turn `fneg` into `fsub -0.0, x`; normalize extract/insert indices to `i32`; patch array load/store pointers; repair switches whose default goes to `unreachable`.
- Integration role: late cleanup/sanitization before final DXIL emission, operating per function with deterministic stage ordering.
- Dependencies: IR builders, instruction iteration, CFG utilities, and a small replacement-value map carried between legalization callbacks.
- Risks/study notes: many transforms assume patterns such as constant GEP byte offsets or discoverable cast chains; stage ordering matters, especially for `extractelement` rewrites and i8 widening.
