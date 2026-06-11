# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-contextual-conversion-tweaks.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-contextual-conversion-tweaks.cpp`
Purpose: tests C++14 changes to contextual conversion selection for `delete` and `switch`, especially when multiple conversion operators exist or some are ref-qualified / templated. Important symbols: `zero_init<T>`, many `A*` / `B*` structs, and array-bound conversions with `X/Y/Z`. Dependencies are contextual conversion ranking, viability filtering, and constant-expression use in array bounds. Integration role: guards dialect-dependent semantic differences between C++11 and C++14. Study note: this file is good for studying how “matching” vs “viable” conversions differ once the standard narrowed contextual-conversion candidate sets.
