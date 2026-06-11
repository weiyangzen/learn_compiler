# Research: sources/llvm-project/clang/lib/AST/JSONNodeDumper.cpp

Source group: `group-004833-aaee85bf1978`
Grouped report: `Docs/researches/groups/group-004833-aaee85bf1978_research.md`

## `sources/llvm-project/clang/lib/AST/JSONNodeDumper.cpp`
- Purpose: emits JSON for many Clang AST node kinds. This is the implementation side of `JSONNodeDumper`, covering declarations, statements, types, comments, template arguments, Objective-C/C++ special cases, source locations, and selected semantic metadata.
- Important symbols:
  - `Visit(...)` overloads are the main dispatch surface for `Attr`, `Stmt`, `Type`, `QualType`, `TypeLoc`, `Decl`, comments, template arguments, ctor initializers, requirements, literals, statements, and many concrete AST subclasses.
  - `addPreviousDeclaration` uses generated `DeclNodes.inc` cases to call `writePreviousDeclImpl(...)` for every concrete `Decl` kind.
  - Source rendering helpers: `writeIncludeStack`, `writeBareSourceLocation`, `writeSourceLocation`, `writeSourceRange`.
  - JSON helpers: `createPointerRepresentation`, `createQualType`, `writeBareDeclRef`, `createBareDeclRef`, `createCastPath`, `createCXXRecordDefinitionData`, `createCXXBaseSpecifier`, `createFPOptions`.
  - Naming/mangling hook: `VisitNamedDecl` uses `ASTNameGen.getName(ND)` when mangled names are meaningful.
- Configuration/data dependencies:
  - Relies on `SourceManager`, `Lexer::MeasureTokenLength`, `ASTContext`, printing policy, comment command traits, and LLVM JSON types.
  - Generated tables/macros from `AttrList.inc`, `DeclNodes.inc`, `TransformTypeTraits.def`, `FPOptions.def` drive enum-to-string coverage.
  - `attributeOnlyIfTrue`/`JOS`/`Inner*Visitor` are central but defined elsewhere in the dumper framework.
- Integration role:
  - Converts Clang semantic AST state into machine-readable JSON, likely backing `-ast-dump=json` style tooling.
  - Balances structural identity (`id` pointer strings) with readable semantic fields (`type`, `name`, `mangledName`, source ranges, template/default-arg provenance).
  - Carefully preserves ABI-relevant and semantic flags for C++, ObjC, vector types, member pointers, linkage-adjacent declarations, exception specs, constructor properties, etc.
- Risks/edge cases:
  - Output stability is sensitive to AST evolution; many `Visit*` functions must be extended when new node kinds or enum cases appear.
  - Pointer-string IDs are process-local identities, useful for graph stitching but not stable across runs.
  - Several intentional omissions/FIXMEs exist: attribute spelling kind, some exception-spec expressions, template-template argument dumping, character literal fidelity, OpenACC/OpenMP clauses mostly empty.
  - `writeBareSourceLocation` deduplicates repeated file/line fields via `LastLoc*` state; consumers must tolerate context-sensitive omission.
  - Mangled names are intentionally suppressed in dependent/local/deduction-guide contexts to avoid meaningless or crashing queries.
- Study notes:
  - Read this as a catalog of which AST facts Clang considers valuable for JSON export.
  - The most reusable patterns are: common prelude per node kind, JSON-only-if-present flags, and helper objects for cross-node references.
  - Good landmarks: `Visit(const Decl*)`, `VisitNamedDecl`, `createQualType`, and `writeSourceLocation`.
