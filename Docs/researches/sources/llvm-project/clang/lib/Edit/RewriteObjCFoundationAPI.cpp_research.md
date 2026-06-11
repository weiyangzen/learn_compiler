# Research: sources/llvm-project/clang/lib/Edit/RewriteObjCFoundationAPI.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Edit/RewriteObjCFoundationAPI.cpp`
Implements Objective-C migrator rewrites from legacy Foundation APIs to literals, boxed expressions, and subscript syntax. Key entry points are `rewriteObjCRedundantCallWithLiteral`, `rewriteToObjCSubscriptSyntax`, and `rewriteToObjCLiteralSyntax`; important helpers include selector/class matching via `NSAPI`, `objectifyExpr`, literal suffix analysis in `getLiteralInfo`, and parenthesization checks for rewritten receivers/operands. Risks/study notes: behavior is heavily selector- and source-range-specific, many conversions intentionally bail out on macros/type dependence/unsafe casts, and correctness depends on `Commit` ordering plus precise AST/source correspondence.
