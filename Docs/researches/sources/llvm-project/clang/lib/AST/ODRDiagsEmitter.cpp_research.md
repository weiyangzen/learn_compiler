# Research: sources/llvm-project/clang/lib/AST/ODRDiagsEmitter.cpp

Source group: `group-004835-a65b170eb53b`
Grouped report: `Docs/researches/groups/group-004835-a65b170eb53b_research.md`

## `sources/llvm-project/clang/lib/AST/ODRDiagsEmitter.cpp`
- Purpose: emits detailed `err_module_odr_violation_*` / `note_module_odr_violation_*` diagnostics once Clang has merged declarations that should satisfy the One Definition Rule but do not.
- Important symbols:
  - `computeODRHash(...)` overloads for `QualType`, `Stmt`, `Decl`, `TemplateArgument`; these are the comparison primitive throughout the file.
  - `getOwningModuleNameForDiagnostic` pulls `Decl::getImportedOwningModule()` for module-qualified diagnostics.
  - `diagnoseSubMismatch*` helpers cover fields, typedefs, vars, ObjC methods/properties/protocol lists, and reusable method-parameter checking.
  - `FindTypeDiffs` walks two `(Decl*, hash)` sequences and returns the first mismatching subdecl pair plus an `ODRMismatchDecl` category.
  - `diagnoseMismatch` overloads handle `CXXRecordDecl`, `RecordDecl`, `FunctionDecl`, `EnumDecl`, `ObjCInterfaceDecl`, and `ObjCProtocolDecl`.
- Dependencies: tightly coupled to `ODRHash`, Clang AST node classes, `DiagnosticsEngine`, `diag::...` IDs from `DiagnosticAST.h`, `LangOpts`, `ASTContext`, and module metadata.
- Integration role: this is the “explain the mismatch” layer above `ODRHash`. It assumes declarations were already merged and uses stored / recomputed ODR hashes plus source ranges to point at the first actionable difference.
- Risks:
  - Heavily “first mismatch wins”; later differences are intentionally not surfaced.
  - Many `assert` / `llvm_unreachable` paths assume upstream merge invariants hold.
  - Diagnostics depend on declaration order and on hash equality being a good structural proxy.
  - Several comments require enum order to stay synchronized with diagnostic option tables.
- Study notes: read this beside `ODRHash.cpp`; most branches are just turning specific hash mismatches into better user-facing notes, especially around method bodies, template defaults, and ObjC protocol/property details.
