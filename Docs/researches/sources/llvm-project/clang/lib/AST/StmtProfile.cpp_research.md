# Research: sources/llvm-project/clang/lib/AST/StmtProfile.cpp

Source group: `group-004839-5db051f49b78`
Grouped report: `Docs/researches/groups/group-004839-5db051f49b78_research.md`

## `sources/llvm-project/clang/lib/AST/StmtProfile.cpp`
- Purpose: implements structural profiling for `Stmt` / `Expr` trees into `llvm::FoldingSetNodeID`, plus a pointer-free ODR-oriented variant used by `Stmt::ProcessODRHash`.
- Important symbols: `StmtProfiler` is the abstract `ConstStmtVisitor` that walks nodes and delegates `VisitDecl`, `VisitType`, `VisitName`, `VisitIdentifierInfo`, `VisitNestedNameSpecifier`, and `VisitTemplateName`. `StmtProfilerWithPointers` profiles via canonical decl/type/template pointers using `ASTContext`. `StmtProfilerWithoutPointers` feeds `ODRHash` instead of raw pointers. `OMPClauseProfiler` and `OpenACCClauseProfiler` extend traversal into directive clauses.
- Dependencies/configuration: tightly coupled to Clang AST node classes, `ASTContext`, `ODRHash`, `llvm::FoldingSetNodeID`, and clause visitors generated from OpenMP/OpenACC definition files. Behavior is gated by `Canonical` and `ProfileLambdaExpr`.
- Integration role: this is the equivalence key builder for AST statements and template-related expressions. It is careful about canonicalization, function/template parameter identity, explicit template args, rewritten/type-dependent operators, lambda handling during deserialization, and directive clause contents.
- Risks: coverage is manually maintained across many AST kinds, so adding new stmt/expr/clause kinds can silently under-profile unless this file is updated. There are explicit gaps and assertions: attributes are skipped in `AttributedStmt`, MS inline asm is unimplemented, `CXXReflectExpr` and `OpenACCBindClause` currently assert, and several FIXME/TODO comments note possible semantic mismatches with ABI or standard equivalence rules.
- Study notes: key special cases are worth reading first: `VisitDecl` canonical handling for template/function parameters, `DecodeOperatorCall` for type-dependent overloaded operators, lambda profiling that hashes signature but often avoids body traversal, and the distinction between pointer-based structural identity and pointer-free ODR hashing.
