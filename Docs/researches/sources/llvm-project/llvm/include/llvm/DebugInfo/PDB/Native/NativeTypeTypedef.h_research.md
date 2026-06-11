# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeTypedef.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeTypedef.h`
Native raw symbol for typedef aliases backed by a `codeview::UDTSym`. Important surface is minimal: stored `Record`, name lookup, and aliased type id. Dependencies are `NativeRawSymbol` and CodeView symbol records; integration-wise this is the native layer behind `PDBSymbolTypeTypedef`. Risk/study note: this uses a symbol record rather than a type record, which is worth remembering when tracing where typedefs come from in PDB data.
