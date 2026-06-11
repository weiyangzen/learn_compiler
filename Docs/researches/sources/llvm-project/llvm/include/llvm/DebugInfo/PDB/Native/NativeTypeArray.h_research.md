# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeArray.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypeArray.h`
Native raw symbol for CodeView array types. Important fields are `Record` (`codeview::ArrayRecord`) and the owning type index `Index`; overridden methods expose element type, index type, qualifiers, element count, and byte length. It depends on `NativeRawSymbol` and CodeView type metadata; integration-wise it backs user-facing `PDBSymbolTypeArray`. Risk/study note: count/length semantics can differ for unusual CV array encodings, so callers should distinguish element count from byte size.
