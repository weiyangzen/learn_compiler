# Research: sources/llvm-project/clang/test/Sema/code_align_ast.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/code_align_ast.c`
Purpose: AST-dump companion for `code_align`, verifying that accepted attributes lower to `AttributedStmt` with `CodeAlignAttr` and folded `ConstantExpr` values. It runs in C and C++11, with FileCheck prefixes for both.
Important symbols/config: `code_align()` checks `for`, `while`, nested `for`, and `do` forms; template `code_align_cpp<A,B>` checks substituted non-type template parameters in the dumped AST. Integration role: complements `code_align.c` by asserting AST shape, not just diagnostics. Risks/study notes: brittle to AST dump formatting/name changes; failures usually mean semantic representation drift rather than user-visible behavior changes.
