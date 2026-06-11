# Research: sources/llvm-project/llvm/lib/Object/DXContainer.cpp

Source group: `group-006367-709329f314cc`
Grouped report: `Docs/researches/groups/group-006367-709329f314cc_research.md`

## `sources/llvm-project/llvm/lib/Object/DXContainer.cpp`
- Purpose: parses DirectX shader containers (`DXBC`/DXIL) and wraps them as an `ObjectFile`-like view where each container part is treated as a section.
- Important symbols/config: parsing primitives `readStruct`, `readInteger`, `readString`; container stages `parseHeader`, `parsePartOffsets`, and per-part handlers such as `parseDXILHeader`, `parseDebugName`, `parseShaderFeatureFlags`, `parseRootSignature`, `parsePSVInfo`, `parseCompilerVersionInfo`; `DirectX::Signature::initialize`, `RootSignature::parse`, and `PSVRuntimeInfo::parse` perform deeper part-specific decoding.
- Dependencies/integration: depends on `llvm/BinaryFormat/DXContainer.h`, endian helpers, `SubtargetFeatures`, and the object-layer interfaces; `DXContainerObjectFile` intentionally stubs out symbols/relocations and only exposes container parts through section APIs.
- Risks/study notes: code is heavily offset-driven and validates bounds before reading, but still relies on manual cursor arithmetic and part-size trust; unsupported features surface as `DXNotSupportedError`; important study areas are part ordering/overlap checks, late PSV parsing dependency on shader kind, and handling of unaligned integer reads in packed part tables.
