# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeUDT.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeUDT.h`
Native raw symbol for class/struct/union UDTs plus modifier wrappers. Key fields are `Index`, optional `Class` or `Union`, optional `Modifiers`, `UnmodifiedType`, and a cached `TagRecord *Tag` used to unify access across class-like records. Dependencies are CodeView class/union/modifier records and `NativeRawSymbol`; integration-wise it implements most structural UDT queries later surfaced by `PDBSymbolTypeUDT` and layout helpers. Risk/study note: optional record storage plus raw `Tag` aliasing makes object-state invariants important.
