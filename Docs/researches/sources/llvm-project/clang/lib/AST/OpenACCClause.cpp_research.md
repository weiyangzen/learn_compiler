# Research: sources/llvm-project/clang/lib/AST/OpenACCClause.cpp

Source group: `group-004835-a65b170eb53b`
Grouped report: `Docs/researches/groups/group-004835-a65b170eb53b_research.md`

## `sources/llvm-project/clang/lib/AST/OpenACCClause.cpp`
- Purpose: implements AST-side construction, RTTI helpers, equality, child traversal, and pretty-printing for OpenACC clause nodes declared in `OpenACCClause.h`.
- Important symbols:
  - `classof` group predicates for abstract clause families (`OpenACCClauseWithParams`, `...WithExprs`, `...WithVarList`, etc.).
  - `Create(...)` factory methods allocate from `ASTContext`, often with trailing storage via `totalSizeToAlloc`.
  - Constructors enforce clause invariants with `assert`, e.g. scalar/integer expressions, constant `collapse` count, matching gang kind/expression counts.
  - `OpenACCClause::children()` dispatches through `OpenACCClauses.def`.
  - `OpenACCClausePrinter` visitor methods serialize each clause back to source-like spelling.
  - `operator==` for `OpenACCBindClause` compares the textual string or identifier payload.
- Dependencies: `ASTContext`, `Expr`, `StringLiteral`, `IdentifierInfo`, LLVM trailing-object utilities, and the generated clause list from `OpenACCClauses.def`.
- Integration role: parser/sema can build compact clause AST objects here; later generic AST traversal uses `children()`, and diagnostics / pretty printers use `OpenACCClausePrinter`.
- Risks:
  - Manual trailing-allocation counts must stay exactly aligned with constructor expectations.
  - `children()` has an asserting default, so adding a new clause kind requires explicit wiring.
  - Semantic validation here is mostly assertion-based, so malformed internal states are treated as bugs, not recoverable user errors.
- Study notes: `self` is dual-form (condition expression or var-list), data-movement clauses (`copy`, `copyin`, `copyout`, `create`) share a common modifier/spelling pattern, and `reduction` precomputes flattened combiner-storage size before placement-new construction.
