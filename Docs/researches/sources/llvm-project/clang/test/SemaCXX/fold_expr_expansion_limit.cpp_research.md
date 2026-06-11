# Research: sources/llvm-project/clang/test/SemaCXX/fold_expr_expansion_limit.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/fold_expr_expansion_limit.cpp`
Purpose: verifies that pack-expanded fold expressions respect `-fbracket-depth` nesting limits. Symbols/config: `seq<T, V...>::zero()` uses `(true && ... && (V == 0))`; `__make_integer_seq` instantiates a 3-element pack with bracket depth set to `2`. Dependencies/integration: the expected error and note lock the diagnostic path from template instantiation into fold-expression expansion. Risks/study: this is specifically about expression nesting accounting, not fold semantics in general.
