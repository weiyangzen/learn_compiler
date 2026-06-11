# Research: sources/llvm-project/llvm/include/llvm/Object/OffloadBinary.h

Source group: `group-006225-a593dc9a1d0b`
Grouped report: `Docs/researches/groups/group-006225-a593dc9a1d0b_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/OffloadBinary.h`
- Purpose: declares LLVM’s serialized offload-image wrapper format used to embed device images plus metadata into host binaries.
- Important symbols: enums `OffloadKind`, `ImageKind`, `OffloadEntryFlags`; `OffloadBinary::Header`, `Entry`, `StringEntry`/`StringEntryV1`, `OffloadingImage`, parser/writer APIs `extractHeader`, `create`, `write`; owning wrapper `OffloadFile`.
- Dependencies/integration: built on `Binary`, `MemoryBuffer`, and `MapVector<StringRef, StringRef>`; intended for linker/runtime extraction of embedded device code and for grouping binaries by `(triple, arch)`.
- Risks/study notes: versioned on-disk ABI matters here; v1 and v2+ differ structurally, and strings are reconstructed by pointer arithmetic into the serialized buffer. Compatibility logic and offset validation are the main areas to inspect in the implementation.
