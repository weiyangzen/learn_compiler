# Research: sources/llvm-project/clang/test/OpenMP/target_update_iterator_ast_print.cpp

Source group: `group-005978-dac1a9afda69`
Grouped report: `Docs/researches/groups/group-005978-dac1a9afda69_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_update_iterator_ast_print.cpp`
Purpose: AST-print regression for OpenMP 5.1 iterator syntax inside `to`/`from` clauses. Important symbols are the two pragmas with `iterator(int it = 0:10): a[it]`; dependency is AST pretty-printing rather than codegen. Integration role: ensures parsed iterator clauses survive round-trip printing with stable source spelling. Risk is low but useful when changing pragma pretty-printer formatting.
