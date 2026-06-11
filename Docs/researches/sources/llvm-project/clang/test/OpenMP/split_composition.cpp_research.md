# Research: sources/llvm-project/clang/test/OpenMP/split_composition.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_composition.cpp`
Composition test for `split` nested inside an outer `omp parallel for`. The only behavior asserted is that the inner transformed loop still produces `.split.iv` in IR while the outer loop remains a regular OpenMP worksharing construct and `body(i, j)` is emitted. Dependencies are nesting/composition between classic OpenMP worksharing and the new transform directive. Risk is transform suppression or IV-name collision inside outlined regions; study it as minimal interoperability coverage.
