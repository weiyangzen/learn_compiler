# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVBinaryReader.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Readers/LVBinaryReader.h`
Purpose: defines the common binary-reader base for object-backed LogicalView readers. Important symbols: `LVSymbolTable` for function-name/address/section lookup, maps for inlinee lines, scope instructions, assembler mappings, virtual-address-to-section mapping, MC disassembly state (`MRI`, `MAI`, `STI`, `MII`, `MD`, `MC`, `MIP`), and helpers for target loading, section/address mapping, instruction creation, and line processing. Dependencies/integration: derives from `LVReader`, depends on LLVM MC and object-file APIs, and is the shared base for both `LVDWARFReader` and `LVCodeViewReader`. Risks/study notes: address interpretation is format- and target-sensitive; WebAssembly address comments show nonstandard PC semantics; symbol-table and section-index correctness are foundational for later line/instruction merges.
