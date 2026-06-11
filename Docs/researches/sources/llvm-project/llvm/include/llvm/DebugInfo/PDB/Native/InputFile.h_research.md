# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InputFile.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/InputFile.h`
Purpose: unified wrapper over a PDB, COFF object, or unknown file used by native CodeView/PDB tooling. Important symbols: `InputFile` with `PointerUnion<PDBFile*, COFFObjectFile*, MemoryBuffer*>`, lazy type/id collections, static `open`, symbol-group iteration, `SymbolGroup` for module/section debug subsection grouping, `SymbolGroupIterator`, `getModuleDebugStream` helpers, and generic iteration helpers (`iterateSymbolGroups`, `iterateModuleSubsections`). Dependencies/integration: heavily used by native PDB tools and `LVCodeViewReader` to abstract over PDB-vs-object inputs. Risks/study notes: many returned references point into owned buffers/sessions; symbol-group iteration has different backing sources for PDBs and objects, so consumers must not assume identical grouping semantics.
