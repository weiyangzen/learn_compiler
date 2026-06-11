# Research: sources/llvm-project/clang/test/Modules/redecl-templates.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/redecl-templates.cpp`
Purpose: tests redeclaration/import of explicit template specializations before implicit instantiation. Important symbols are templates `A`, alias `X`, functions `f/g`, variable templates `v/w`, then inclusion of `a.h` containing explicit specializations. Integration role is ensuring imported specialization declarations suppress unintended instantiation; risk case shown by expected redefinition of `v<1>` because variable-template explicit specializations are definitions.
