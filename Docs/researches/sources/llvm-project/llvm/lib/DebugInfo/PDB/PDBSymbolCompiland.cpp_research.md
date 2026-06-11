# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolCompiland.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolCompiland.cpp`
Purpose: compiland-specific helpers, mainly resolving the source file path/name for a compilation unit. Key logic is `getSourceFileFullPath()`, which tries raw symbol data, `cwd`/`src` env children, `Session.findOneSourceFile`, then source-file enumeration filtered by `PDB_Lang` and file extension; `getSourceFileName()` strips the basename. Integration: bridges PDB compile-unit metadata into source-oriented symbolization/reporting. Risks/study: the resolution logic is heuristic and Windows-path biased, defaults missing language to `Cpp`, and only recognizes a fixed extension list.
