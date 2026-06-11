# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NamedStreamMap.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NamedStreamMap.cpp`
- Implements the serialized string-buffer plus offset-index hash map used by the info stream to map names like `/names` to stream numbers.
- `NamedStreamMapTraits` defines hash/storage conversion; `load()` reads a string blob then `OffsetIndexMap`, while `commit()` writes the inverse. `appendStringData()` stores NUL-terminated names.
- Integration is with `InfoStream`, `PDBFileBuilder`, and named-stream creation. Risk: `getString()` asserts the offset is in-bounds rather than returning an error.
