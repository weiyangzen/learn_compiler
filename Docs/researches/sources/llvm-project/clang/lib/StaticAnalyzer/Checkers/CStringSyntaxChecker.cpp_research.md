# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringSyntaxChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringSyntaxChecker.cpp`
- Purpose: flow-insensitive AST checker for common size-argument anti-patterns in `strncat`, `strlcpy`, and `strlcat`.
- Important symbols/config: `WalkAST` uses `StmtVisitor` and helpers `sameDecl`, `isSizeof`, `isStrlen`, `isOne`, `containsBadStrncatPattern`, and `containsBadStrlcpyStrlcatPattern`. `CStringSyntaxChecker` hooks `check::ASTCodeBody`.
- Dependencies: AST-only machinery (`CallExpr`, `UnaryExprOrTypeTraitExpr`, `BinaryOperator`, `DeclRefExpr`) plus `CheckerContext::isCLibraryFunction` for callee identification and `BugReporter` for direct basic reports.
- Integration role: complements `CStringChecker.cpp` by catching suspicious source patterns before symbolic execution matters. It does not model state; it flags recognizable misuse idioms.
- Risks: heuristics are intentionally narrow. It mostly recognizes declaration-based expressions and integer literals, so aliases, macros, casts, nontrivial arithmetic, and non-`DeclRefExpr` destinations may evade detection. Pointer arithmetic handling in `containsBadStrlcpyStrlcatPattern` is simple and only looks for `dst + literal`.
- Study notes: this checker is pattern-matching advice, not semantic proof. The emitted diagnostics are phrased as “anti-pattern” warnings with concrete replacement suggestions.
