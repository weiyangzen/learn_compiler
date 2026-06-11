# Research: sources/llvm-project/clang/include/clang/AST/DeclOpenACC.h

Source group: `group-004768-727553122221`
Grouped report: `Docs/researches/groups/group-004768-727553122221_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclOpenACC.h`

- Purpose: AST declaration nodes for declarative OpenACC directives, currently `declare` and named `routine`.
- Important symbols/configuration: `OpenACCConstructDecl` is the common base, despite the comment saying it is “not part of the Decl inheritance tree” it does inherit `Decl`; it stores directive kind, directive/end locations, and an `ArrayRef`-style clause view set once via `setClauseList()`. `OpenACCDeclareDecl` and `OpenACCRoutineDecl` use `llvm::TrailingObjects` to tail-allocate `const OpenACCClause *` arrays. `OpenACCRoutineDecl` additionally stores a required named function reference (`Expr *FuncRef`) and parenthesis locations.
- Dependencies: relies on `ASTContext` allocation, `Decl`, `OpenACCClause`, `OpenACCDirectiveKind`, source locations, and LLVM trailing-object helpers/uninitialized-copy utilities.
- Integration role: provides compact AST nodes for pragma-like OpenACC declarations that can be serialized/deserialized (`ASTDeclReader`/`Writer`) and queried through `Decl` polymorphism and source ranges.
- Risks: clause storage is single-assignment and leaf-owned; misuse of `setClauseList()` or mismatched trailing allocation counts would corrupt layout. `OpenACCRoutineDecl` explicitly cannot represent implicit-name routine directives here, so callers must route unnamed forms elsewhere as the comment notes.
- Study notes: the design is intentionally minimal compared with OpenMP. The important pattern is “base stores view, leaf owns trailing storage”.
