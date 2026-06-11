# Research: sources/llvm-project/clang/test/SemaTemplate/sizeof-pack.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/sizeof-pack.cpp`
Checks `sizeof...` over NTTP reference packs and lambda init-capture packs. `f<int &...Ns>()` and `g<T...>()` under C++11 validate pack counting, with init-capture pack support diagnosed as an extension. Integration role is pack-size evaluation plus extension warning coverage.
