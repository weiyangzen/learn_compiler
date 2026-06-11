# Research: sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerWriter.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/DXContainer/DXContainerWriter.cpp`
- Purpose: serializes the DXContainer intermediate object back to bytes.
- Important symbols: `finalize`, `write`.
- Dependencies/integration: computes per-part offsets from `Object::headerSize()`, writes the DXBC header, offset table, and part headers/data to `raw_ostream`.
- Risks/study notes: handles big-endian hosts by byte-swapping header, offsets, and sizes before emission. `finalize()` assumes it is called once; it asserts `Offsets` is initially empty.
