# Research: sources/llvm-project/clang/test/OpenMP/for_collapse_messages.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/for_collapse_messages.cpp`
- Purpose: diagnostic coverage for the `collapse` clause on `omp for`, including constant-expression validation and required loop-depth enforcement.
- Important symbols/configuration: templated `tmain<T,S,N,ST>()`, `main`, and `imperfectlyNestedLoops()`, with cases for missing parentheses, non-ICE expressions, non-positive values, duplicate `collapse`, oversized values, malformed syntax, and insufficient/imperfect loop nests.
- Dependencies: parser, constant-expression evaluation, OpenMP loop-nest shape analysis, and template-instantiation diagnostics.
- Integration role: locks down front-end rules for when a `collapse(n)` is well-formed and whether the following statement actually provides `n` perfectly nested `for` loops.
- Risks: loop-shape diagnostics can shift as parser/sema recovery evolves, especially around imperfect nesting. Version-tagged behavior around nested blocks is partially split for 4.5 vs 5.0.
- Study notes: this file is the semantic companion to the collapse lowering checks in `for_codegen.cpp`; together they show both legality and implementation expectations.
