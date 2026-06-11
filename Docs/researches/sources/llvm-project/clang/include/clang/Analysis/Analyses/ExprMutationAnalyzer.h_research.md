# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/ExprMutationAnalyzer.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ExprMutationAnalyzer.h`
- Purpose: query whether an expression, declaration, or pointee is mutated within a statement subtree, with memoization and function-parameter support.
- Important symbols:
  - `ExprMutationAnalyzer::Memoized` caches expression results, pointee results, and per-function parameter analyzers.
  - `Analyzer` inner class exposes `findMutation` / `findPointeeMutation` for `Expr` and `Decl`.
  - Numerous specialized finders: direct/member/array/cast/range-loop/reference/function-arg mutation, plus pointee mutation variants.
  - `FunctionParmMutationAnalyzer` memoizes mutation queries for `ParmVarDecl` over a function body.
- Dependencies: AST matchers, `ASTContext`, LLVM dense maps, `unique_ptr`.
- Integration role: higher-level analyses can cheaply ask “is this mutated?” without manually writing AST traversals; likely reused by diagnostics/refactoring logic.
- Risks / subtle points:
  - Memoization is scoped to a statement/context and shared into parameter analyzers; stale caches would be dangerous if reused across AST changes.
  - Uses AST matchers internally (`BoundNodes`-based helpers), so behavior depends on matcher selection and may miss non-patterned mutations.
  - Unevaluated statements are explicitly ignored via `isUnevaluated`.
- Study notes: the header reveals the mutation taxonomy; to understand behavior, trace finder ordering and memoization maps first.
