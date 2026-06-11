# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypePointer.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeTypePointer.h`
Native raw symbol for pointer and reference types, with support for both simple and non-simple CodeView pointer encodings. Important fields are `TI` and optional `PointerRecord Record`; overrides expose pointee type, size, CV qualifiers, reference/rvalue-reference flags, member-pointer classification, and inheritance flavor for member pointers. Dependencies are CodeView type indices/records and `NativeRawSymbol`; integration-wise it backs `PDBSymbolTypePointer`. Risk/study note: behavior differs materially when `Record` is absent, so simple-type pointers likely use implicit decoding paths.
