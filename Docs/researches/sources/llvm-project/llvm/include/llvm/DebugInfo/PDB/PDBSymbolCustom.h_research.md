# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCustom.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCustom.h`
Wrapper for compiler-specific/custom symbols that do not fit standard categories. The only extra API is `getDataBytes(SmallVector<uint8_t, 32> &)`. Dependencies include `SmallVector` and raw-symbol forwarding. Integration-wise this is an escape hatch for vendor-defined symbol payloads. Risk/study note: consumers must understand the opaque byte format themselves.
