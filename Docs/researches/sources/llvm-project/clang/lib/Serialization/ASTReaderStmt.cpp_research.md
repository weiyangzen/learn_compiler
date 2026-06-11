# Research: sources/llvm-project/clang/lib/Serialization/ASTReaderStmt.cpp

Source group: `group-004987-7dcc09a53bd3`
Grouped report: `Docs/researches/groups/group-004987-7dcc09a53bd3_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTReaderStmt.cpp`

Purpose: implements statement/expression deserialization for Clang AST files and modules. `ASTReader::ReadStmt`, `ReadExpr`, `ReadSubExpr`, and especially `ReadStmtFromStream` rebuild `Stmt`/`Expr` objects from serialized bitstream records, pairing low-level `StmtCode` tags with concrete AST node constructors and then populating fields through `ASTStmtReader`.

Important symbols and structure:
- `ASTStmtReader : StmtVisitor<ASTStmtReader>` is the field-population visitor. Creation and population are split: `ReadStmtFromStream` first picks the right empty shell via `CreateEmpty`/placement `new`, then `Reader.Visit(S)` fills it.
- `ASTRecordReader &Record` is the primary decoding API: reads ints, bools, source locations/ranges, types, decls, substatements, attributes, template arguments, OpenMP/OpenACC clause lists, tokens, APValues, etc.
- `CurrentUnpackingBits` with `BitsUnpacker` is central for compact ABI-like encoding of per-node bitfields. Examples: `Expr` dependence/value/object kind, `IfStmt` optional members, `DeclRefExpr` template/qualifier/found-decl flags, FP-feature presence, cast kinds, OpenMP directive state.
- Shared field-count constants (`NumStmtFields`, `NumExprFields`, `NumObjCObjectLiteralFields`, `NumExprBits`) are invariants between serializer and deserializer. Many constructors read from fixed offsets in `Record[...]` before visitation.
- `ReadTemplateKWAndArgsInfo`, `readConstraintSatisfaction`, and `readSubstitutionDiagnostic` are local helpers for repeated serialized substructures.
- `ReadStmtFromStream` uses `StmtEntries` keyed by current bit offset to support `STMT_REF_PTR`, so the format can reference previously deserialized nodes within the stream.
- The stream is documented as reverse Polish notation: subexpressions arrive before parents, and `StmtStack` is expected to end with exactly one value after `STMT_STOP`.

Dependencies:
- Deeply coupled to Clang AST node definitions in `clang/AST/*` and serialization wire-format definitions in `clang/Serialization/ASTBitCodes.h` and `ASTRecordReader.h`.
- Depends on node-specific `CreateEmpty` / `CreateDeserialized` APIs and trailing-object layouts staying consistent with serialized metadata.
- Uses `ASTContext` for allocation, string lifetime (`backupStr`), APValue cleanup registration, and auxiliary object construction (`CXXBaseSpecifier`, `EmbedDataStorage`, requirement objects, etc.).
- Handles many language extensions/subsystems: Objective-C, C++, coroutines, CUDA, OpenCL, OpenMP, OpenACC, SYCL, HLSL, Microsoft extensions, concepts/constraints, reflection placeholder.

Integration role:
- This is the read-side twin of Clang statement/expression serialization. It is on the critical path for loading precompiled headers, modules, and serialized AST fragments.
- The file is effectively a compatibility boundary: bitcode record order, bit packing, optional-field conventions, and empty-shell sizing must match the writer exactly.
- The visitor layer ensures per-node reconstruction after generic dispatch in `ReadStmtFromStream`; the dispatch switch is the authoritative map from `StmtCode` to node allocation strategy.

Risks and sharp edges:
- Format fragility is high. Many paths rely on strict field order, exact bit widths, and positional `Record[...]` indexing. Any serializer/deserializer drift can silently corrupt ASTs or trip assertions.
- Many invariants are `assert`-only (`NumArgs`, `NumTemplateArgs`, FP-feature flags, path sizes, object counts). Release builds may accept malformed/corrupt data further before failing.
- `VisitCXXReflectExpr` is explicitly unimplemented and hard-asserts; `EXPR_REFLECT` can be allocated but not populated yet.
- Several branches consume “already read” fields with `skipInts(1)` or comments like “field was read in ReadStmtFromStream”; these are easy maintenance hazards if constructor pre-read logic changes.
- `STMT_REF_PTR` depends on bit offsets after prior stmt records; changes in record placement semantics could break identity/reference restoration.
- OpenMP/OpenACC coverage is broad but repetitive; adding new directive kinds requires changes both in allocation switch and visitor population, plus matching clause/count conventions.
- Some paths note missing test coverage (`ObjCAutoreleasePoolStmt`, `ObjCAtSynchronizedStmt`, `ObjCAtThrowStmt`), suggesting weaker regression protection.

Study notes:
- Read this file in two passes: first `ReadStmtFromStream` for allocation/dispatch, then matching `Visit*` methods for field layout.
- Track patterns by family: base visitor (`VisitStmt`, `VisitExpr`), optional trailing objects, packed-bit flags, and “CreateEmpty + populate” reconstruction.
- When researching a specific node, check three things here: which `StmtCode` allocates it, what pre-read counts/flags shape storage, and what `Visit*` order fills afterward.
- The most reusable mental model is “serialized schema = constructor sizing metadata + ordered field replay”; almost every node follows that template.
