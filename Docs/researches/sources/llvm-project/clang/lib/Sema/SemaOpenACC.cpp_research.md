# Research: sources/llvm-project/clang/lib/Sema/SemaOpenACC.cpp

Source group: `group-004976-6cf9ef0ad813`
Grouped report: `Docs/researches/groups/group-004976-6cf9ef0ad813_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaOpenACC.cpp`

Purpose: semantic analysis for OpenACC constructs that is not clause-specific. The file validates directive placement, loop-associated-statement rules, variable/reference forms, routine directives, and builds OpenACC AST nodes and helper “recipe” AST for private/firstprivate/reduction lowering.

Important symbols/configuration:
- `SemaOpenACC::AssociatedStmtRAII`: core state-management object for nested construct analysis. It snapshots/restores active compute construct info, loop clause state, reduction clause stack, collapse/tile depth tracking, and loop scheduling restrictions.
- `ActOnConstruct`, `ActOnStartStmtDirective`, `ActOnEndStmtDirective`, `ActOnAssociatedStmt`, `ActOnStartDeclDirective`, `ActOnEndDeclDirective`: top-level directive lifecycle, from evaluation context setup through AST node creation (`OpenACC*Construct::Create`, `OpenACCDeclareDecl::Create`).
- `ActOnIntExpr`, `ActOnVar`, `ActOnCacheVar`, `ActOnArraySectionExpr`, `CheckVarIsPointerType`: reusable expression validators for integer expressions, legal variable references, cache operands, and OpenACC array-section syntax.
- `ActOnForStmtBegin/End`, `ActOnRangeForStmtBegin`, `ActOnWhileStmt`, `ActOnDoStmt`, and `ForStmtBeginChecker`: enforce OpenACC loop-form requirements, especially for `loop`, `collapse`, `tile`, and non-`seq` associated loops.
- Routine handling: `ActOnRoutineName`, `CheckRoutineDecl` (named and unnamed forms), `ActOnEndRoutineDeclDirective`, `ActOnEndRoutineStmtDirective`, `CheckLastRoutineDeclNameConflict`, `ActOnVariableDeclarator`, `ActOnVariableInit`, `ActOnFunctionDeclarator`, `ActOnEndOfTranslationUnit`.
- Lowering-prep helpers: `CreatePrivateInitRecipe`, `CreateFirstPrivateInitRecipe`, `CreateReductionInitRecipe`, `CreateReductionCombinerRecipe`, plus `GenerateReductionInitRecipeExpr`.
- Behavior is gated by `LangOpts.OpenACC`; some checks also depend on C++ features (operator overloads, lambdas, record special members).

Dependencies:
- Uses OpenACC AST/decl/stmt nodes (`DeclOpenACC.h`, `StmtOpenACC.h`), OpenACC enum kinds/diagnostics, generic `Sema` services for conversions, initialization, overload resolution, special-member lookup, tentative analysis scopes, recovery expressions, and AST consumer callbacks.
- Strongly tied to AST node classes such as `OpenACCCollapseClause`, `OpenACCTileClause`, `OpenACCReductionClause`, `ArraySectionExpr`, `CXXForRangeStmt`, and attribute classes like `OpenACCRoutineDeclAttr` / `OpenACCRoutineAnnotAttr`.

Integration role:
- This file is the semantic coordinator between parsed OpenACC syntax and the Clang AST. It records temporary state while parsing associated statements, emits OpenACC-specific diagnostics early, attaches routine metadata to declarations, and constructs helper AST recipes that later lowering/codegen can consume for privatization and reductions.
- It also notifies the `ASTConsumer` at end of translation unit through `HandleOpenACCRoutineReference`, so routine references survive beyond local semantic analysis.

Risks / tricky behavior:
- State is highly RAII-driven; correctness depends on `AssociatedStmtRAII` restoring and selectively preserving the right pieces of loop/compute context.
- Template-instantiation suppression is selective. Many checks intentionally skip or defer diagnostics for dependent expressions to avoid duplicate errors; this means behavior differs between first parse and instantiation.
- Loop validation is stricter than generic C/C++ loop parsing: collapse/tile depth, intervening code, monotonic increments, allowed loop-variable categories, and kernels/gang nesting all interact.
- `ActOnArraySectionExpr` performs partial recovery by manufacturing `RecoveryExpr`s and dummy lengths; callers must tolerate partially-invalid but structurally present AST.
- Reduction recipe generation is ambitious: it synthesizes initializer expressions and combiner operations, including field-wise fallback for records. Pointer reductions are intentionally left unresolved in init generation, so downstream codegen must handle missing recipes.
- Routine handling mixes attrs and standalone decl nodes. Bind-clause conflict rules, “magic static” tracking, and named vs unnamed routine forms can be easy to break if surrounding declaration flow changes.

Study notes:
- Read the file in three layers: directive lifecycle, loop/variable validation, then routine/reduction-recipe support.
- The `ForStmtBeginChecker` logic is the core of OpenACC loop legality; track how `LoopWithoutSeqInfo`, `CollapseInfo`, and `TileInfo` are updated and consumed.
- For lowering-related work, focus on `Create*Recipe` helpers: they encode what semantic guarantees codegen can expect for private/firstprivate/reduction initialization and combining.
