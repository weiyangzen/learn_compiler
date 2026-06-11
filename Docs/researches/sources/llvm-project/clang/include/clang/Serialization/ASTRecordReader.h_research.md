# Research: sources/llvm-project/clang/include/clang/Serialization/ASTRecordReader.h

Source group: `group-004813-bbe879d209fe`
Grouped report: `Docs/researches/groups/group-004813-bbe879d209fe_research.md`

## `sources/llvm-project/clang/include/clang/Serialization/ASTRecordReader.h`
- Purpose: defines `ASTRecordReader`, a thin structured reader over `ASTReader::RecordData` for decoding one serialized record at a time.
- Important symbols: `readRecord` resets state from a `BitstreamCursor`; `Idx` tracks the current field position; convenience readers cover core serialized entities: decls, types, selectors, identifiers, statements, source locations/ranges, template arguments, attrs, OpenMP/OpenACC payloads, and numeric values.
- Dependencies: wraps `ASTReader` and a `serialization::ModuleFile`; inherits `serialization::DataStreamBasicReader<ASTRecordReader>` from `AbstractBasicReader`, so low-level scalar/template decoding comes from the generic AST streaming layer while this class supplies Clang-specific object reconstruction.
- Integration role: this is the ergonomic decoding surface used by deserializer implementations elsewhere. It centralizes “advance index and map local IDs through `ASTReader`” logic so decl/type readers do not manipulate raw record vectors directly.
- Risks: correctness depends on strict record layout agreement with `ASTRecordWriter` / `ASTWriter`. Most methods are positional and unchecked beyond raw bounds; consuming fields in the wrong order will silently corrupt subsequent reads.
- Study notes: compare this API with `ASTRecordWriter`; the pairing reveals the wire format vocabulary Clang considers stable at the AST-serialization layer.
