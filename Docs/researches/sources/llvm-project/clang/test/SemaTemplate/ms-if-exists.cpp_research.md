# Research: sources/llvm-project/clang/test/SemaTemplate/ms-if-exists.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-if-exists.cpp`
Exercises MS `__if_exists` / `__if_not_exists` with templates. It covers non-dependent names (`Nontemplate::type`, `Nontemplate::value`), ignored dependent checks (`T::X`, `T::bar`), and illegal parameter-pack uses. Integration role is extension-specific parsing and conditional declaration emission; main risk is that dependent cases are intentionally ignored with warnings, so behavior is nonstandard and easy to regress.
