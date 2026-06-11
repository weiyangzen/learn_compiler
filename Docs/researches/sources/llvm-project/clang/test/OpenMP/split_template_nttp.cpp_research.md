# Research: sources/llvm-project/clang/test/OpenMP/split_template_nttp.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_template_nttp.cpp`
Template instantiation test for using a non-type template parameter as a `counts` operand. `f<N>()` contains `counts(N, omp_fill)` and the explicit instantiation `f<5>()` must lower to IR with `.split.iv` and a first-partition bound of 5. Dependencies are template constant substitution and split lowering after instantiation. Risk is failing to treat instantiated NTTP values as valid integral constant expressions.
