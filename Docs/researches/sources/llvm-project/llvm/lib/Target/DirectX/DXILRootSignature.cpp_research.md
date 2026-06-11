# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILRootSignature.cpp

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILRootSignature.cpp`
- Purpose: parses `dx.rootsignatures` named metadata into structured `mcdxbc::RootSignatureDesc` objects and provides printer/wrapper pass support.
- Important symbols: `extractMdIntValue`, `reportError`, `analyzeModule`, `RootSignatureAnalysis::run`, and `RootSignatureAnalysisPrinter::run`.
- Dependencies: depends on `DXILMetadataAnalysis`, `DXContainerRootSignature`, HLSL root-signature metadata/parser/validation helpers, and LLVM metadata APIs.
- Integration role: foundational analysis pass for later validation and metadata emission; it turns raw metadata into a queryable map from entry function to root-signature description.
- Risks: parsing is strict about metadata shape and version validity; malformed metadata yields diagnostics and omission rather than partial recovery. `AllowNullFunctions` is a special-case mode only for `rootsig` environment modules.
- Study notes: after parsing, it patches offsets (`RootParameterOffset`, `StaticSamplersOffset`) to match DXContainer emission expectations rather than trusting source metadata to carry those layout fields.
