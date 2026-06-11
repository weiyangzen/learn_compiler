# Research: sources/llvm-project/clang/include/clang/Serialization/ASTRecordWriter.h

Source group: `group-004813-bbe879d209fe`
Grouped report: `Docs/researches/groups/group-004813-bbe879d209fe_research.md`

## `sources/llvm-project/clang/include/clang/Serialization/ASTRecordWriter.h`
- Purpose: defines `ASTRecordWriter`, the per-record serializer counterpart to `ASTRecordReader`.
- Important symbols: `Emit` writes a record then queued substatements; `EmitStmt` writes substatements first; `AddOffset` records bit-offset fields that are rewritten relative to the record in `PrepareToEmit`; `StmtsToEmit` and `OffsetIndices` implement deferred substatement emission and relative-offset patching.
- Dependencies: wraps `ASTWriter`, reuses `DataStreamBasicWriter<ASTRecordWriter>`, and delegates most object-ID encoding to `ASTWriter` (`AddDeclRef`, `AddTypeRef`, `AddIdentifierRef`, `AddSelectorRef`, `AddSourceLocation`, `AddPath`, etc.).
- Integration role: provides the structured “write fields into one record” layer used by higher-level AST serialization code. It isolates record-local concerns from whole-file concerns such as global ID assignment or block layout.
- Risks: relative offset handling is easy to misuse; `PrepareToEmit` asserts stored offsets precede the current record. Statement queue ordering is also subtle because `Emit` and `EmitStmt` differ in when substatements flush.
- Study notes: pay attention to the API symmetry with `ASTRecordReader`, especially for complex payloads like template argument locations, qualifiers, attrs, and OpenMP/OpenACC nodes.
