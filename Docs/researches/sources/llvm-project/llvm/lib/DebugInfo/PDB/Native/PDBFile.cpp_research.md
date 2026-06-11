# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBFile.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PDBFile.cpp`
- Low-level immutable PDB/MSF reader: parses superblock/FPM/directory, exposes stream/block metadata, and lazily loads high-level streams (`Info`, `Dbi`, `Tpi`, `Ipi`, `Publics`, `Symbols`, `/names`, `/src/headerblock`).
- Key dependencies are `MappedBlockStream`, `BinaryStreamReader`, `RawError`, and all per-stream classes. `safelyCreateIndexedStream()`/`safelyCreateNamedStream()` are the main guarded stream constructors.
- Integration role is foundational for the entire native reader. Risks: many lazy getters cache mutable state; several `has*` helpers swallow errors and degrade to `false`, which can hide structural issues.
