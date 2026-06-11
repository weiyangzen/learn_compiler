# Research: sources/llvm-project/clang/test/PCH/ms-if-exists.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/ms-if-exists.cpp`
Purpose: exercises MSVC `__if_exists` / `__if_not_exists` inside a template across PCH serialization. `f(T)` conditionally compiles `t.foo()` or an invalid `int *i = t;`, and explicit instantiations for `HasFoo` / `HasBar` check that the right branch was preserved and instantiated. Risk is delayed member existence checks becoming stale after PCH load.
