# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/FormatUtil.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/FormatUtil.h`
Purpose: shared formatting utilities for native PDB dumping and pretty-printing. Important symbols: helper macros for enum/flag rendering, `formatUnknownEnum`, `formatSegmentOffset`, section-characteristic formatting, list typesetting helpers, `formatChunkKind` / `formatSymbolKind` / `formatTypeLeafKind`, and `fmtle()` for formatting little-endian packed integrals. Dependencies/integration: consumed heavily by `LinePrinter` and native dump tools. Risks/study notes: formatting logic encodes user-visible text conventions; `fmtle` avoids manual unpacking when printing raw on-disk structs.
