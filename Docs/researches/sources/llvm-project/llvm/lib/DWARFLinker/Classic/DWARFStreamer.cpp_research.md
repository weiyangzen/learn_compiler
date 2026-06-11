# Research: sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFStreamer.cpp

Source group: `group-006318-d7f8f6082883`
Grouped report: `Docs/researches/groups/group-006318-d7f8f6082883_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFStreamer.cpp`
- MC/AsmPrinter-backed emission layer for the classic linker; turns already-cloned DIEs and patch data into actual DWARF sections in assembly or object output form.
- Important symbols: `createStreamer`, `init`, `emitCompileUnitHeader`, `emitDIE`, `emitStrings`, `emitStringOffsets`, `emitLineTableForUnit`, `emitDwarfDebugRangeListFragment`, `emitDwarfDebugLocListFragment`, `emitDwarfDebugAddrs*`, `emitPub*ForUnit`, `emitDebugNames`, `emitMacroTables`, `emitCIE`, `emitFDE`.
- Build/runtime configuration comes from target `Triple` and `OutputFileType`; `init` wires up target-specific `MC*` objects, `AsmPrinter`, and section handles, then maintains explicit section-size counters used by later patching.
- Integration role: `DWARFLinker.cpp` delegates all physical section emission here after analysis/cloning has decided contents and offsets.
- Risks: section-size counters must stay perfectly synchronized with emitted bytes; some features are partial or unsupported (`opcode_operands_table`, `DW_MACRO_*_import`, `strx` macro forms converted to `strp`, type-unit `.debug_names` unsupported); line-table emission is largely hand-rolled for dsymutil compatibility.
- Study notes: DWARF v5 range/location lists use base-address plus offset-pair encodings with `DebugDieValuePool`; line-table prologue emission handles both v2-v4 and v5 formats, including directory/file tables and optional checksum/inline-source payloads.
