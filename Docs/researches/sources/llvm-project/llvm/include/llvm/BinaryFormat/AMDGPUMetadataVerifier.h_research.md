# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/AMDGPUMetadataVerifier.h

Source group: `group-006165-620dc1a005f1`
Grouped report: `Docs/researches/groups/group-006165-620dc1a005f1_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/AMDGPUMetadataVerifier.h`
- Purpose: declares a verifier/coercer for AMDGPU HSA metadata encoded as MsgPack.
- Important symbols: `AMDGPU::HSAMD::V3::MetadataVerifier` with `Strict` mode; internal helpers verify scalars, integers, arrays, map entries, kernel args, and kernels; public `verify(msgpack::DocNode&)`.
- Dependencies: `MsgPackReader.h` node types, `function_ref`, `StringRef`, and `std::optional`.
- Integration role: validation layer between raw MsgPack metadata and AMDGPU consumers; non-strict mode can normalize untyped metadata into expected shapes.
- Risks: behavior differs materially by `Strict`; callers need to know whether coercion is acceptable. Since helpers mutate `DocNode &`, verification may also normalize data, not just inspect it.
- Study notes: the header shows schema granularity: map-entry validation is key-based and kernel-centric, so the effective schema is hard-coded in the implementation rather than expressed declaratively here.
