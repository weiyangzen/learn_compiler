# Research: sources/llvm-project/clang/test/Modules/merge-using-decls.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-using-decls.cpp`
Purpose/role: large regression matrix for merging using-declarations/access-declarations across modules and language modes. Important symbols/configuration: include order toggled by `ORDER`, templates `Use` / `UseAll`, classes `C/D/E/F`, type `Q`, C++17 overload ambiguity check `q.f(q)`, and many expected errors describing missing members from module `A` or `B`. Dependencies/integration: `%S/Inputs/merge-using-decls/a.h` and `b.h`. Risks/study notes: this file documents how incompatible merged class definitions surface when dependent using declarations are instantiated.
