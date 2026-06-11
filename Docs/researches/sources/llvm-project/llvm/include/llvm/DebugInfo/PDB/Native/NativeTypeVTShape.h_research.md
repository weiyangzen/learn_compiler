# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeVTShape.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeVTShape.h`
Native raw symbol for virtual-table shape metadata. Important members are `TI` and `VFTableShapeRecord Record`; accessors expose qualifier flags and entry count. Dependencies are CodeView vftable-shape records and `NativeRawSymbol`; integration-wise this is referenced by base-class and UDT symbols that need vftable layout metadata. Risk/study note: only shape/count information is present here, not actual slot targets.
