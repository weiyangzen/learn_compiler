# Research: sources/llvm-project/clang/test/OpenMP/split_serialize_module.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_serialize_module.cpp`
Module-interface serialization test for split. `SplitMod.cppm` exports `splitfoo(int n)` containing `#pragma omp split counts(2, omp_fill)`, then `UseSplitMod.cpp` imports it and `-ast-dump-all` must still show `OMPSplitDirective` and `OMPCountsClause`. Dependencies are C++20 modules, BMI emission/import, and AST serialization of new OpenMP nodes. Risk is module serialization gaps for OpenMP 6.0 constructs.
