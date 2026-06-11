# Research: sources/llvm-project/llvm/lib/Object/OffloadBinary.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/OffloadBinary.cpp`
- Purpose: parse, write, and extract LLVM offload binary containers and discover embedded device images in objects, bitcode, archives, or raw offload blobs.
- Important symbols: `SharedMemoryBuffer`, `extractOffloadFiles`, `OffloadBinary::extractHeader`, `OffloadBinary::create`, `OffloadBinary::write`, `extractOffloadBinaries`, and the string/enum converters for `OffloadKind` and `ImageKind`.
- Dependencies/integration: integrates with `ObjectFile`, `Archive`, lazy IR module loading, ELF section typing, and `StringTableBuilder`; produces `OffloadFile` objects backed by shared memory.
- Risks: correctness depends on alignment checks and sometimes copying buffers to restore alignment; header/entry validation is explicit but limited to visible bounds checks; `areTargetsCompatible` only implements extra feature logic for AMDGPU and intentionally rejects exact matches.
