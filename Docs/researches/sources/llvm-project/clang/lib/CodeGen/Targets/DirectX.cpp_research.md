# Research: sources/llvm-project/clang/lib/CodeGen/Targets/DirectX.cpp

Source group: `group-004896-9646807e7226`
Grouped report: `Docs/researches/groups/group-004896-9646807e7226_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/DirectX.cpp`
- Purpose: maps HLSL resource/buffer types to DirectX-specific LLVM target extension types rather than defining a new ABI.
- Important symbols: `DirectXTargetCodeGenInfo::getHLSLType`, `getHLSLPadding`, `isHLSLPadding`. Resource classes become `dx.TypedBuffer`, `dx.RawBuffer`, `dx.Texture`, `dx.CBuffer`, `dx.Sampler`, or `dx.Padding`.
- Dependencies/integration: depends on `HLSLAttributedResourceType`, `HLSLBufferLayoutBuilder`, DXIL enums (`ResourceClass`, `ResourceDimension`, `ResourceKind`), and `ConvertTypeForMem` for contained element types.
- Risks/study notes: resource encoding is metadata-like and shape-sensitive. `Texture` path asserts resource is not also raw-buffer; unsupported dimensions hit `llvm_unreachable`. Constant-buffer lowering requires contained struct layout synthesis and returns `nullptr` if that fails.
