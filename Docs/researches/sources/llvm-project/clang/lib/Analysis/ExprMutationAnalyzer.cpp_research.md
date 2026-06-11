# Research: sources/llvm-project/clang/lib/Analysis/ExprMutationAnalyzer.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/ExprMutationAnalyzer.cpp`
- Purpose: AST-matcher-based analysis that detects whether an expression, declaration, or pointee is potentially mutated anywhere within a statement subtree or function body.
- Important symbols: `canExprResolveTo()` and `ExprPointeeResolve` normalize aliasing-like AST patterns; many custom AST matchers capture conservative relationships; `ExprMutationAnalyzer::Analyzer` exposes `findMutation()` / `findPointeeMutation()` and memoizes results; mutation finders cover direct assignment/inc-dec, member mutation, array element mutation, casts, range-fors, references, non-const function args, and pointee escapes; `FunctionParmMutationAnalyzer` recurses into templated function bodies for forwarding-reference cases.
- Dependencies and integration: heavily depends on `ASTMatchers`, `Stmt`/`Expr` hierarchy, and `ASTContext`; intended for diagnostics/refactorings that need a cheap mutation query rather than full alias analysis.
- Behavioral details: treats taking an address, non-const ref binding, unresolved dependent calls, move-only smart-pointer dereference/arrow, and some dependent-type operations conservatively as mutation; skips unevaluated contexts via `isUnevaluated()`.
- Risks: intentionally conservative, so false positives are expected; recursive cross-function parameter analysis is memoized to avoid infinite recursion but still only follows specific patterns; dependent-type cases are often classified as mutating because resolution is unavailable pre-instantiation.
- Study notes: this file is mostly about encoding C++ mutation heuristics into matcher form; understanding the boundary between “expression mutation” and “pointee mutation” matters.
