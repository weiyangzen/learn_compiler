# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSourceFile.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeSourceFile.h`
Native implementation of `IPDBSourceFile`, binding a PDB file id to a `codeview::FileChecksumEntry`. Important symbols are the stored `Session`, `FileId`, and value-copied `Checksum`, which back filename, checksum text/type, and compiland enumeration. It depends on CodeView checksum records and `NativeSession`; integration-wise it is the source-file object handed out by session/source-file queries and by `SymbolCache`. Risk/study note: checksum formatting and file-id identity are not shown here, so consumers should treat these accessors as thin wrappers over DBI/C13 data.
