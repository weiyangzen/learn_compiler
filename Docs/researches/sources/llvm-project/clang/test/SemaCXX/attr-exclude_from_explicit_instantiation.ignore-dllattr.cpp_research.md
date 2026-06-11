# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.ignore-dllattr.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.ignore-dllattr.cpp`
Purpose: large Windows/Mingw/Cygwin test for precedence between `exclude_from_explicit_instantiation` and `dllexport`/`dllimport`. It exercises template and non-template contexts, members, nested classes, explicit instantiations, imported class definitions, and target-specific warning text (`msc` vs `gnu`). Integration role is declaration-attribute conflict resolution in DLL semantics.
