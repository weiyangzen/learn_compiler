# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped.cpp`
Large file-scope unused-entity suite: static functions, anonymous namespaces, member functions, templates/specializations, variable templates, header inclusion, constexprs, friend behavior, linkage-sensitive “not needed and will not be emitted” cases, and local anonymous types. Main risks/study points are the explicit FIXMEs where warnings are still missing or intentionally suppressed due to linkage uncertainty.
