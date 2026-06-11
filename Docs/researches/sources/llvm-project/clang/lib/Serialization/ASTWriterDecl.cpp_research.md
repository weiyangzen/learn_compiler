# Research: sources/llvm-project/clang/lib/Serialization/ASTWriterDecl.cpp

Source group: `group-004988-58408283a5ee`
Grouped report: `Docs/researches/groups/group-004988-58408283a5ee_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTWriterDecl.cpp`
Purpose: declaration-side serializer for Clang AST/PCH/modules. It turns `Decl`/`DeclContext` graphs into bitstream records, picks compact abbrevs for common shapes, and coordinates module/PCH-specific policies like reduced BMI elision and eager decl emission.

Important symbols/configuration:
- `ASTDeclWriter : DeclVisitor<...>` is the main encoder. Each `Visit*Decl` appends fields to `ASTRecordWriter Record`, sets `serialization::DeclCode Code`, and sometimes `AbbrevToUse`.
- Cross-cutting helpers:
  - `Visit(Decl*)` handles deferred payloads after per-kind encoding: `TypeLoc` for `DeclaratorDecl`, function bodies, var initializers, field in-class initializers, and nested `DeclContext` blocks.
  - `VisitDecl`, `VisitNamedDecl`, `VisitTypeDecl`, `VisitValueDecl`, `VisitDeclaratorDecl` encode shared bases.
  - `VisitRedeclarable` serializes redecl chains plus “first local decl” bookkeeping for mixed local/imported chains.
- Reduced BMI / module codegen policy:
  - `shouldVarGenerateHereOnly`, `shouldFunctionGenerateHereOnly`, `CanElideDeclDef`.
  - `GeneratingReducedBMI` gates omission of bodies/initializers and some specializations.
- Template plumbing:
  - `AddTemplateSpecializations`, `AddFirstSpecializationDeclFromEachModule`, `RegisterTemplateSpecialization`.
  - Preserves enough specialization metadata for lazy loading and update records.
- Writer integration:
  - `ASTWriter::WriteDecl`, `isRequiredDecl`, `ASTRecordWriter::AddFunctionDefinition`.
  - `WriteDeclAbbrevs()` defines bitcode abbrevs for common decl/expr/stmt forms; these are tightly coupled to exact field order and fixed widths.
- Safety tripwires:
  - Multiple `static_assert(DeclContext::Num*Bits == N)` enforce serializer updates when AST bitfields change.

Dependencies:
- Core serialization types: `ASTWriter`, `ASTRecordWriter`, `ASTReader`, `serialization::DeclCode`.
- AST nodes across C/C++/ObjC/OpenMP/OpenACC/HLSL.
- LLVM bitstream APIs via `BitCodeAbbrev`, `BitstreamWriter`.
- Relies on `ASTContext`, `SourceManager`, and external AST source / chained reader behavior.

Integration role:
- This is the declaration half of the serializer; it delegates statement/expression payloads to `ASTRecordWriter::AddStmt` and the stmt writer.
- It also feeds module update structures such as `DeclUpdates`, `UpdatedDeclContexts`, `SpecializationsUpdates`, `PartialSpecializationsUpdates`, `ModularCodegenDecls`, and `EagerlyDeserializedDecls`.
- `WriteDeclAbbrevs` contributes shared abbrevs used later by `ASTWriterStmt.cpp` as well.

Risks:
- Extremely order-sensitive encoding. Reader/writer drift will corrupt deserialization silently; the abbrev layouts and `Visit*` field order are ABI-like contracts.
- Reduced BMI heuristics can drop definitions/specializations based on linkage/visibility. Any mismatch with reader or importer expectations risks missing codegen/frontend semantics.
- Redeclaration serialization is subtle; the FIXME in `VisitRedeclarable` notes incomplete handling once imported declarations appear mid-chain.
- Namespace/import/module update side effects (`UpdatedDeclContexts`, anonymous namespace reopen handling) are easy to break with local changes.
- Function/var emission policy mixes language rules, module semantics, and codegen flags; regressions here affect both AST size and downstream code generation.

Study notes:
- Read this alongside `ASTReaderDecl.cpp`; every `Visit*` layout here must match reader reconstruction order.
- The recurring pattern is: encode base classes first, append kind-specific payload, then set `Code` and maybe `AbbrevToUse`.
- The fastest way to reason about space/perf tradeoffs is through `BitsPacker` usage and `WriteDeclAbbrevs()`.
