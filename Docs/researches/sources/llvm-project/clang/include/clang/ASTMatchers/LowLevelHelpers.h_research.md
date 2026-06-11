# Research: sources/llvm-project/clang/include/clang/ASTMatchers/LowLevelHelpers.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/LowLevelHelpers.h`
- Purpose: exposes a small matcher-adjacent helper API that works directly on AST nodes without requiring the matcher framework.
- Important symbols:
  - Two overloads of `matchEachArgumentWithParamType` for `CallExpr` and `CXXConstructExpr`.
  - Callback shape: `function_ref<void(QualType /*Param*/, const Expr * /*Arg*/)>`.
- Dependencies: `Expr`, `ExprCXX`, `Type`, LLVM `function_ref`.
- Integration role: reusable low-level utility for clients that need argument/parameter pairing but either cannot or should not use full AST matchers for performance reasons.
- Risks / subtle points:
  - Interface reveals no fallback behavior for mismatched arg/param counts or variadics; users need implementation knowledge from `.cpp` before relying on edge-case semantics.
- Study notes: tiny header, but relevant because it signals matcher logic has been factored for reuse in analysis/perf-sensitive code.
