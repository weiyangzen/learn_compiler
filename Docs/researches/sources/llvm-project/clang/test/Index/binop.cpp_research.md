# Research: sources/llvm-project/clang/test/Index/binop.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/binop.cpp`
`-test-print-binops` regression enumerating almost every binary and compound assignment operator, plus `.*` and `->*`. Integration role is mapping AST binary operator kinds to printed `BinOp` codes; risk is operator-kind renumbering or printing drift.
