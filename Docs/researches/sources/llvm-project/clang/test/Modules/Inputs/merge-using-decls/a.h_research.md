# Research: sources/llvm-project/clang/test/Modules/Inputs/merge-using-decls/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/merge-using-decls/a.h`
Defines structs `X`, `YA`, `Z` and templates `C/D/E/F` with various `using` declarations; force-instantiates several. Role is using-declaration merge baseline, including C++17 pack `using T::f...`. Risk/study: using-kind/typename distinctions matter.
