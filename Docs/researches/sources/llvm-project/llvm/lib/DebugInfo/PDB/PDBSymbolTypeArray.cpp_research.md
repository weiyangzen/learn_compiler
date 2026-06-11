# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolTypeArray.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolTypeArray.cpp`
Purpose: array-type adapter with both normal and right-side declarator dumping. Key pieces are `dump` and `dumpRight`, both forwarding to `PDBSymDumper`. Integration: supports C-style type rendering where array syntax appears after the name/type core. Risks/study: actual formatting policy lives in the dumper; this file only wires dispatch.
