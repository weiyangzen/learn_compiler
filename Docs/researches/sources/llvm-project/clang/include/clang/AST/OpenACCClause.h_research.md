# Research: sources/llvm-project/clang/include/clang/AST/OpenACCClause.h

Source group: `group-004772-e0789fa8606e`
Grouped report: `Docs/researches/groups/group-004772-e0789fa8606e_research.md`

## `sources/llvm-project/clang/include/clang/AST/OpenACCClause.h`

Purpose: declares Clang AST node types for OpenACC clauses, plus shared traversal/printing infrastructure. This is a header-only type/layout surface: most `Create(...)` factories and some helpers are declared here and implemented elsewhere.

Important symbols and structure:
- `OpenACCClause` is the polymorphic base. It stores `OpenACCClauseKind` and `SourceRange`, exposes `children()` for AST traversal, and requires valid begin/end locations.
- Zero-argument clause nodes are mostly thin wrappers over the base: `OpenACCAutoClause`, `OpenACCFinalizeClause`, `OpenACCIfPresentClause`, `OpenACCIndependentClause`, `OpenACCSeqClause`, `OpenACCNoHostClause`.
- `OpenACCClauseWithParams` adds `LParenLoc` for parenthesized clauses.
- `OpenACCClauseWithCondition`, `OpenACCClauseWithExprs`, `OpenACCClauseWithSingleIntExpr`, and `OpenACCClauseWithVarList` are the main reusable mixin-style bases for condition, expression-list, single-int, and var-list clauses.
- Many concrete clauses use `llvm::TrailingObjects` for compact AST storage: `OpenACCDeviceTypeClause`, `OpenACCSelfClause`, `OpenACCWaitClause`, `OpenACCNumGangsClause`, `OpenACCTileClause`, `OpenACCGangClause`, most var-list clauses, and `OpenACCReductionClause`.
- `OpenACCBindClause` is notable for using `std::variant<const StringLiteral *, const IdentifierInfo *>` to model either string or identifier arguments.
- Data-mapping and privatization clauses carry extra codegen-facing recipe state:
  - `OpenACCPrivateRecipe`, `OpenACCFirstPrivateRecipe`
  - `OpenACCReductionRecipe`, `OpenACCReductionRecipeWithStorage`
- `OpenACCClauseVisitor<Impl>` dispatches by `OpenACCClauseKind` using `OpenACCClauses.def`, including alias spellings.
- `OpenACCClausePrinter` builds on the visitor to print clause syntax.

Dependencies visible in this file:
- Clang AST/core types: `ASTContext`, `Expr`, `Stmt`, `VarDecl`, `StringLiteral`, `IdentifierInfo`, `SourceLocation`, `SourceRange`, `PrintingPolicy`.
- OpenACC enums/config from `clang/Basic/OpenACCKinds.h`: clause kinds, default kinds, modifier kinds, gang kinds, reduction operators, identifier-location pairs.
- LLVM utilities: `iterator_range`, `ArrayRef`, `MutableArrayRef`, `TrailingObjects`, `any_of`, `enumerate`, `uninitialized_copy`.
- Macro-driven clause lists from `clang/Basic/OpenACCClauses.def`.

Integration role:
- This header defines the AST representation that other Clang layers consume. The `Create(...)` factories imply AST allocation through `ASTContext`; `children()` integrates clauses into generic AST walkers; `ASTReaderStmt`/`ASTWriterStmt` friendship on `OpenACCDefaultClause` shows serialization support; `OpenACCClausePrinter` provides source-like reconstruction.
- Alias spellings such as `PCopy`/`PresentOrCopy` are normalized into shared node classes while preserving spelling via stored `OpenACCClauseKind`.

Risks and sharp edges:
- Many invariants are enforced only with `assert`, so malformed construction in non-assert builds could silently corrupt assumptions.
- `children()` implementations use `reinterpret_cast` over internal storage; correctness depends on exact field/trailing-object layout.
- `OpenACCSelfClause` has overloaded semantics (`condition expr` vs `var list`) encoded via `std::optional<bool> HasConditionExpr`; this is compact but easy to misuse, hence the many asserts.
- Trailing-object classes are layout-sensitive and ABI-fragile if fields/order/counting helpers change.
- Reduction/private recipe structs mix semantic/codegen metadata into AST nodes, so bugs here can affect later lowering despite the syntax looking simple.
- Some classes preserve optional syntax distinctions (`wait` plain vs paren form, `collapse(force:...)`, copy/create modifier lists); downstream code must not treat these as interchangeable.

Study notes:
- Read this file by clause-family, not class-by-class: no-arg, parameterized scalar, expr-list, var-list, and recipe-bearing clauses.
- The recurring design pattern is “store syntax category in enum + compact payload in trailing storage + expose typed accessors.”
- `OpenACCClauses.def` is central: it drives visitor/printer completeness and alias handling.
- `OpenACCWaitClause`, `OpenACCSelfClause`, and `OpenACCReductionClause` are the most complex examples and good anchors for understanding how syntax complexity maps into AST storage.
