# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSymbolEnumerator.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSymbolEnumerator.h`
Represents one enum constant as a native raw symbol. Key data are the owning `NativeTypeEnum &Parent` and copied `codeview::EnumeratorRecord Record`; overridden accessors expose name, value, type id, parent ids, data kind, and CV qualifier flags. Dependencies are `NativeRawSymbol`, `NativeTypeEnum`, and CodeView type records; integration-wise this is produced when enumerating children of enum types. Risk/study note: value conversion goes through `Variant`, so signedness and width handling matter.
