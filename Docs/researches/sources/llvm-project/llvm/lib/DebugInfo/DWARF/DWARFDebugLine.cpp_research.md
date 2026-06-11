# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugLine.cpp

Source group: `group-006322-b0d3227dbd7e`
Grouped report: `Docs/researches/groups/group-006322-b0d3227dbd7e_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugLine.cpp`

- Purpose: full parser, dumper, and query engine for `.debug_line` / `.debug_line.dwo` line tables across DWARF v2-v6.
- Important symbols:
  - Prologue parsing:
    - `versionIsSupported()`
    - `Prologue::parse()`
    - `parseV2DirFileTables()`
    - `parseV5EntryFormat()`
    - `parseV5DirFileTables()`
  - File/dir metadata:
    - `ContentTypeTracker` tracks optional LNCT fields like MD5, source, mod time, size.
    - `Prologue::getFileNameByIndex()` resolves raw/base/relative/absolute file paths with v4/v5 index semantics.
  - State machine:
    - `ParsingState`, `advanceAddrOpIndex()`, `advanceForOpcode()`, `handleSpecialOpcode()`.
    - `LineTable::parse()` interprets standard/extended/special opcodes, emits rows/sequences, and tolerates many recoverable issues.
  - Query APIs:
    - `lookupAddress()`, `lookupAddressRange()`, `getFileLineInfoForAddress()`, `getSourceByIndex()`.
  - Section traversal:
    - `SectionParser` iterates multiple concatenated line tables and heuristically handles alignment padding between them.
- Dependencies/configuration:
  - Uses `DWARFDataExtractor`, `DWARFFormValue`, `DWARFContext`, `DWARFUnit`, path utilities, and `DILineInfoSpecifier`.
  - Behavior differs significantly before/after DWARF v5 for directory/file tables and indexing.
  - Address size may come from the unit or from the line-table prologue.
- Integration role:
  - Backbone for address-to-file/line mapping, inlining info enrichment, local variable source location lookup, and `.debug_line` dumping through `DWARFContext`.
- Risks:
  - Very spec-dense and permissive; many malformed constructs are downgraded to recoverable errors, which preserves dumping but can blur failure modes.
  - Multi-operation instructions (`MaxOpsPerInst > 1`) are only “experimentally supported”; lookups may be inaccurate.
  - Alignment heuristic in `SectionParser::moveToNextTable()` may skip to a later valid-looking table after corruption.
  - Different index bases in v2-v4 vs v5 (`File`/directory numbering) are easy maintenance hazards.
- Study notes:
  - Read in four passes: prologue layout -> opcode interpreter -> row/sequence indexing -> query helpers.
  - `Row` and `Sequence` are the durable semantic outputs; almost everything else exists to build or query them.
  - The parser intentionally separates unrecoverable table-structure failures from recoverable metadata problems.
