# Research: sources/llvm-project/clang/test/CoverageMapping/conditional-operator.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/conditional-operator.c`
- Purpose: Compares coverage mapping for GNU binary conditional `x ? : y` and ordinary ternary `x ? x : y`.
- Important symbols/config: `binary_conditional`, `ternary_conditional`; checks branch plus gap/file regions around each operator form.
- Dependencies/integration/risk: Expression-form regression coverage; GNU extension handling is the notable edge.
