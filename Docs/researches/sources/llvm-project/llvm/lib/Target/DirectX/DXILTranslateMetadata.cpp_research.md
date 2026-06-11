# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILTranslateMetadata.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILTranslateMetadata.cpp`
- Purpose: converts LLVM metadata into DXIL-compatible metadata, emits required named metadata nodes (`dx.resources`, `dx.entryPoints`, versions, shader model), and strips incompatible metadata.
- Important symbols: `DiagnosticInfoValidateMD`, `emitResourceMetadata`, `getShortShaderStage`, `getEntryPropAsMetadata`, `constructEntryMetadata`, `emitEntryMD`, `emitValidatorVersionMD`, `emitShaderModelVersionMD`, `emitDXILVersionTupleMD`, `emitTopLevelLibraryNode`, `translateBranchMetadata`, `translateLoopMetadata`, `translateInstructionMetadata`, `cleanModuleFlags`, and `translateGlobalMetadata`.
- Dependencies: consumes `DXILResourceAnalysis`, `DXILResourceTypeAnalysis`, `ShaderFlagsAnalysis`, and `DXILMetadataAnalysis`; uses LLVM metadata builders and DirectX-specific enums/entry properties.
- Integration role: final metadata-shaping pass before writing DXIL, translating front-end annotations into exactly the named metadata/instruction metadata forms the DXIL container/validator expect.
- Risks: metadata compatibility is allowlist-based and destructive, so unsupported named metadata and instruction metadata are dropped; entry-property support is partial and emits errors for unsupported-but-requested features like invalid wave-size usage by shader model.
- Study notes: loop metadata translation only preserves a narrow unroll-hint subset and rebuilds self-referential distinct nodes; module flags with behaviors newer than LLVM 3.7 are downgraded to `Warning` for compatibility.
