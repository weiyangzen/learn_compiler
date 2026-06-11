# Research: sources/llvm-project/clang/include/clang/AST/IgnoreExpr.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/IgnoreExpr.h`
- Purpose: header-only utilities for stripping syntactic/implicit wrapper nodes from expressions until a fixed point.
- Important symbols: `IgnoreExprNodes` generic fixed-point combinator; single-step helpers for specific wrapper classes such as implicit casts, all casts, lvalue casts, base casts, parens, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, builtin `__builtin_expect`, elidable constructors, and logical-not.
- Dependencies/configuration: depends on `Expr.h` and `ExprCXX.h`; implemented entirely with `dyn_cast` and small semantic checks (`CastKind`, `GenericSelectionExpr` dependence, postfix operator shape).
- Integration role: normalizes expressions for diagnostics, analyses, matchers, and transforms that care about the underlying semantic operand rather than wrapper nodes introduced by parsing/Sema.
- Risks: the helpers encode policy, not just mechanics; different functions deliberately skip different wrapper sets. The `FIXME` in `IgnoreImplicitCastsExtraSingleStep` documents behavior drift relative to `IgnoreParenImpCasts()`, so consumers must choose carefully.
- Study notes: this file is best read as a menu of normalization policies. The fixed-point template makes it easy to compose custom stripping behavior without duplicating loops.
