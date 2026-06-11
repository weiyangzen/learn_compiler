# Research: sources/llvm-project/clang/test/OpenMP/for_ordered_clause.cpp

Source group: `group-005870-ee74b541fdae`
Grouped report: `Docs/researches/groups/group-005870-ee74b541fdae_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_ordered_clause.cpp`
- Purpose: diagnostic test for the `ordered` clause on `omp for`, especially the parameterized form and its interaction with `collapse`.
- Important symbols/configuration: template `tmain<T,S,N,ST>`, helper `foobool`, numerous malformed `ordered(...)` spellings, large constants, non-ICE expressions, and checks that `ordered(n)` requires enough nested loops and must be compatible with `collapse`.
- Dependencies: Clang constant-expression evaluation, OpenMP clause parsing, template-instantiation diagnostics, and multi-loop counting for ordered regions.
- Integration role: validates parser recovery, positivity/range requirements for the ordered parameter, duplicate-clause rejection, “value does not refer to a value” cases, and the rule that `ordered` parameter must be at least the `collapse` parameter.
- Risks: a classic brittle parser/Sema test because it mixes syntax errors, ICE rules, and loop-counting notes; template note line numbers can shift easily.
- Study notes: good reference for the old `ordered`-clause model on `omp for`. The repeated “expected N for loops” diagnostics are the key behavioral checks.
