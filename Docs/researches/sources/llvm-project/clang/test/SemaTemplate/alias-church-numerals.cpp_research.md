# Research: sources/llvm-project/clang/test/SemaTemplate/alias-church-numerals.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-church-numerals.cpp`
Metaprogramming demonstration that alias templates can encode Church numerals and compose them through partial application. `Zero`, `Succ`, `Add`, `Mul`, `Increment`, and `TwoHundredAndFiftySix` ultimately define `Arr` twice as `int[256]`, verifying equivalence without diagnostics. Integration role is alias-template substitution/composition depth, especially nested template-template parameters.
