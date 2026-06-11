# Research: sources/llvm-project/clang/lib/AST/OpenMPClause.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/OpenMPClause.cpp`
- Purpose: implements most concrete OpenMP AST clause behavior in Clang, including child traversal, clause-specific factory/allocation routines, pretty-printing, trait serialization, and target-trait matching.
- Important symbols: `OMPClause::children()` / `used_children()` dispatch through `llvm/Frontend/OpenMP/OMP.inc`; `OMPClauseWithPreInit::get` and `OMPClauseWithPostUpdate::get` classify clauses that own synthesized setup/update AST; many `Create` / `CreateEmpty` helpers allocate trailing storage with `ASTContext::Allocate` and `totalSizeToAlloc`.
- Data/layout patterns: many clauses store parallel trailing arrays (`var refs`, `privates`, `inits`, `updates`, mapper refs, loop data, etc.) and fill them with `llvm::copy`; several clauses also carry `PreInit` or `PostUpdate` expressions for semantic lowering.
- OpenMP mapping support: `OMPClauseMappableExprCommon` computes component/declaration counts, derives element types for array sections, and finds attach-pointer expressions; `OMPMapClause` / `OMPToClause` / `OMPFromClause` / device-pointer clauses depend on that packed representation.
- Printing/integration role: `OMPClausePrinter` converts AST back to source-like syntax, with many version/platform/syntax-sensitive cases (`default`, `allocate`, `map`, motion clauses, OpenMP extensions like `ompx_*`), so this file sits on the AST boundary between parser/semantic analysis and diagnostics/serialization.
- Trait support: `OMPTraitInfo` converts trait sets/selectors/properties to match info, printable text, and a mangled form; `TargetOMPContext` loads target feature state from `ASTContext` and checks ISA traits against `TargetInfo`.
- Risks/study notes: this file is highly maintenance-sensitive because every new clause kind must be threaded through multiple switches/printers/classifiers; trailing-object counts must exactly match later accessors; many invariants are only `assert`-guarded; helper logic like `findAttachPtrExpr` is heuristic and directive-sensitive.
