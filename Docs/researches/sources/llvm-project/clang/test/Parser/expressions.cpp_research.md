# Research: sources/llvm-project/clang/test/Parser/expressions.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/expressions.cpp`
- Purpose: tests postfix parsing after unary/primary expressions in C++20 and quality of associated diagnostics.
- Key details: `postfix_after_unary` rejects postfix `->`, `(`, `[` after `new`, `sizeof`, `alignof`, `noexcept`, `requires`, and label addresses; `unusual_primary_exprs` confirms postfixes *do* parse after null literals and builtin expressions.
- Integration/risk/study notes: important boundary test between unary-expression and postfix-expression parsing.
