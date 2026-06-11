# Research: sources/llvm-project/clang/lib/AST/ODRHash.cpp

Source group: `group-004835-a65b170eb53b`
Grouped report: `Docs/researches/groups/group-004835-a65b170eb53b_research.md`

## `sources/llvm-project/clang/lib/AST/ODRHash.cpp`
- Purpose: computes stable cross-run hashes for AST fragments so Clang can cheaply compare declarations, types, statements, template arguments, and constant values for ODR checking.
- Important symbols:
  - Front-door APIs: `AddStmt`, `AddDecl`, `AddSubDecl`, `AddType`, `AddQualType`, `AddTemplateArgument`, `AddTemplateParameterList`, `AddStructuralValue`, `CalculateHash`.
  - `ODRDeclVisitor` hashes supported declaration kinds structurally; `ODRTypeVisitor` does the same for types.
  - High-level aggregators: `AddCXXRecordDecl`, `AddRecordDecl`, `AddFunctionDecl`, `AddEnumDecl`, `AddObjCInterfaceDecl`, `AddObjCProtocolDecl`.
  - `isSubDeclToBeProcessed` defines the supported subdecl subset and filters implicit / wrong-parent decls.
  - `CalculateHash` bit-packs deferred booleans before calling `FoldingSetNodeID::computeStableHash()`.
- Dependencies: Clang AST visitors, `NestedNameSpecifier`, `TemplateArgument`, `APValue`, and LLVM folding-set hashing infrastructure.
- Integration role: provides the structural identity used by `ODRDiagsEmitter` and by AST merge logic; `FunctionDecl::getODRHash()` is explicitly preloaded for function/method comparisons.
- Risks:
  - Support is intentionally partial in places (`TODO: Support these cases`, skipped decl kinds, skipped specialization contexts).
  - Hashes are order-sensitive for subdecl lists, parameters, bases, protocol references, and template args.
  - Many special cases exist to avoid unstable pointer-based hashing (`APValue` LValues/member pointers, canonical decl use, `definitionOrSelf()`).
  - `VisitParmVarDecl` explicitly does not hash default args; those are diagnosed later in `ODRDiagsEmitter`.
- Study notes: the key distinction is `AddDecl` for identity-ish naming/canonical info versus `AddSubDecl` for full structural content. Also note the deliberate exclusions around template specializations and local/implicit decls.
