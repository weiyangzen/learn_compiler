# Research: sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugLinesSubsection.cpp

Source group: `group-006321-3ba6f559a7ab`
Grouped report: `Docs/researches/groups/group-006321-3ba6f559a7ab_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/CodeView/DebugLinesSubsection.cpp`
- Purpose: parses and serializes CodeView `Lines` debug subsections, including per-file line blocks and optional column info. `LineColumnExtractor` validates `LineBlockFragmentHeader`, computes expected payload size from `NumLines`, and rejects undersized/corrupt blocks with `CodeViewError`.
- Important symbols: `DebugLinesSubsectionRef::initialize` reads `LineFragmentHeader` then an extracted array of `LineColumnEntry`; `DebugLinesSubsection::createBlock`, `addLineInfo`, and `addLineAndColumnInfo` build writable blocks; `commit` emits `LineFragmentHeader` plus one `LineBlockFragmentHeader` per block; `calculateSerializedSize` mirrors that layout. `hasColumnInfo()` is driven by `LF_HaveColumns`.
- Dependencies / integration / risks: tied to `DebugChecksumsSubsection` via `mapChecksumOffset(FileName)` and to `BinaryStreamReader/Writer` for wire format I/O. Writer-side invariants rely on asserts (`Lines.size()==Columns.size()` when columns exist), so malformed builder usage is mostly debug-checked rather than runtime-checked. Constructor accepts `DebugStringTableSubsection &Strings` but this implementation only stores `Checksums`, so string-table coupling is not visible here.
