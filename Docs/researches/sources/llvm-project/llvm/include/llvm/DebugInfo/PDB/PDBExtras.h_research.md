# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBExtras.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBExtras.h`
Formatting helpers for PDB enums, variants, versions, and tag statistics, plus generic `dumpSymbolField`. Important exports are many `operator<<` overloads and `dumpPDBSourceCompression`. Dependencies are `raw_ostream`, CodeView enums, and `PDBTypes`; integration-wise dumpers and symbol pretty-printers rely on this header. Risk/study note: output stability matters if tools/tests compare text dumps.
