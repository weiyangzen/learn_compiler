# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-reduction-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-reduction-clause.cpp`
Purpose: major semantic test for reduction legality on combined loops, especially combined-construct-specific interactions. Important symbols/config: scalar/composite structs, array and sub-array references, invalid composite-of-composite reduction paths, and conflicts with `num_gangs`, `gang(dim>1)`, nested reductions, and nested construct operator consistency. Dependencies/integration: exercises deep Sema logic for reduction variable classification, combiner formation, clause interaction, and region nesting rules. Risks/study notes: high-value file for understanding policy edges; many diagnostics depend on both clause order and nested-region context.
