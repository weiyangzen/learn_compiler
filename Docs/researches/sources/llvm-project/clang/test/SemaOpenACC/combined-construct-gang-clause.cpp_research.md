# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-gang-clause.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-gang-clause.cpp`
Purpose: semantic matrix for `gang` clause restrictions across `parallel`, `serial`, and `kernels` combined loops. Important symbols/config: templated helpers `ParallelTempl`, `StaticIsIntegralTempl`, `SerialTempl`, `KernelsTempl`; conversion types `Converts`, `S`; and many duplicate/interaction diagnostics with `num_gangs`. Dependencies/integration: drives construct-specific legality of `num`, `dim`, `static`, duplicate entries, integral-convertibility, nested-region restrictions, and cross-clause conflicts. Risks/study notes: this is one of the richer policy tests; if OpenACC clause interaction logic changes, many diagnostics here will shift together.
