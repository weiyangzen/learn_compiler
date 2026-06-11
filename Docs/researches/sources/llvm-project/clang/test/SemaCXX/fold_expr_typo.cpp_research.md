# Research: sources/llvm-project/clang/test/SemaCXX/fold_expr_typo.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/fold_expr_typo.cpp`
Purpose: checks that typo/undeclared-name diagnostics inside fold-expression contexts do not suppress correct pack-expansion errors. Symbols/config: template function `foo` and member template `A::foo` combine undeclared `Unknown` with unexpanded packs `T` and `U`. Dependencies/integration: front-end diagnostic regression test for multiple simultaneous errors in variadic contexts. Risks/study: useful when studying error recovery order around fold parsing versus template-pack validation.
