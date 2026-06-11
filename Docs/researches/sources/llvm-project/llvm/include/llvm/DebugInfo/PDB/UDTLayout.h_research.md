# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/UDTLayout.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/UDTLayout.h`
Higher-level layout-analysis API for UDTs. Important classes are `LayoutItemBase`, `VBPtrLayoutItem`, `DataMemberLayoutItem`, `VTableLayoutItem`, `UDTLayoutBase`, `BaseClassLayout`, and `ClassLayout`; they compute used bytes, padding, child/base collections, virtual-base-pointer handling, and nested-layout expansion from `PDBSymbolTypeUDT` plus child symbols. Dependencies include many PDB symbol wrappers, `BitVector`, and container utilities. Integration-wise this is the structural view needed for class layout inspection tools. Risk/study note: elision, virtual bases, and padding accounting are subtle and highly dependent on correct child ordering/offsets.
