# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolCustom.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolCustom.cpp`
Purpose: wrapper for compiler-specific custom symbols. Key logic is `getDataBytes`, which forwards raw payload extraction into a `SmallVector<uint8_t, 32>`, plus the dumper forwarder. Integration: gives higher layers access to opaque vendor data while keeping ownership in the raw symbol. Risks/study: interpretation of the byte payload is intentionally absent here.
