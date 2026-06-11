# Research: sources/llvm-project/llvm/include/llvm/Object/DXContainer.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/DXContainer.h`
- Purpose: DirectX container reader and `ObjectFile` adapter for DXIL/DXBC containers, including shader metadata parts such as root signatures, PSV runtime info, signatures, hashes, and compiler/debug info.
- Important symbols: `ViewArray<T>` provides safe-ish unaligned/little-endian iteration over part-local arrays; `DirectX::RootSignature`, `RootParameterView`, and related views decode root signature structures across versions; `DirectX::PSVRuntimeInfo` parses shader validation/runtime metadata via a `std::variant`; `DXContainer` parses parts and caches optional decoded records; `DXContainerObjectFile` maps parts onto LLVM’s section-style `ObjectFile` API.
- Dependencies: `llvm/BinaryFormat/DXContainer.h` and `llvm/MC/DXContainerInfo.h` define raw DXBC/DXIL records; `ObjectFile`, `Error`, `Triple`, `SubtargetFeatures`, and `Endian` underpin parsing and object exposure.
- Integration role: lets generic LLVM binary/object tooling treat DXContainer parts like sections while also exposing DirectX-specific higher-level queries.
- Risks: many view types rely on part-internal offsets and version-specific struct sizes; `ViewArray` silently zero-fills truncated trailing fields by design, which is convenient but can hide producer/version mismatches unless callers also validate version/stride; iterator state copies part headers, so correctness depends on `updateIteratorImpl`.
- Study notes: the architecture is layered: raw part walking in `DXContainer`, semantic decoders in `DirectX::*`, then generic tool-facing adaptation in `DXContainerObjectFile`.
