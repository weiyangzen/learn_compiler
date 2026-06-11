# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugFrame.cpp

Source group: `group-006322-b0d3227dbd7e`
Grouped report: `Docs/researches/groups/group-006322-b0d3227dbd7e_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFDebugFrame.cpp`

- Purpose: parses `.debug_frame` / `.eh_frame`, prints CIE/FDE entries, and builds unwind tables from decoded call frame instructions.
- Important symbols:
  - `createUnwindTable(const FDE*)` and `createUnwindTable(const CIE*)` convert parsed CFI instructions into `UnwindTable` rows using `parseRows`.
  - `getCIEId()` abstracts `.debug_frame` vs `.eh_frame` CIE sentinel values.
  - `CIE::dump()` and `FDE::dump()` print headers, augmentation/personality/LSDA info, CFI instructions, and derived unwind rows.
  - `DWARFDebugFrame::parse()` walks frame entries, distinguishes CIE vs FDE, handles EH augmentation parsing, links FDEs to prior CIEs, and parses instruction bodies.
  - `getEntryAtOffset()` and `dump()` provide random-access or full dump support.
- Dependencies/configuration:
  - Depends on `DWARFCFIPrinter`, `DWARFUnwindTablePrinter`, `DWARFCFIProgram`, `DWARFExpression`, and DWARF EH pointer encodings.
  - Constructor takes architecture, `IsEH`, and EH frame base address for PC-relative decoding.
- Integration role:
  - Used by `DWARFContext::getDebugFrame()` / `getEHFrame()` and section dumping.
- Risks:
  - `.eh_frame` augmentation parsing is complex and format-sensitive; malformed augmentation lengths or encodings abort parsing.
  - FDE parsing depends on already-seen CIEs; missing CIE causes fatal error.
  - Zero-length EH CIE terminator handling is special-cased.
- Study notes:
  - Understand three layers separately: raw frame entry parsing, instruction pretty-printing, unwind row synthesis.
  - EH and non-EH entries differ materially in pointer encoding and CIE reference semantics.
