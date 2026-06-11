# Research: sources/llvm-project/clang/test/SemaCXX/abstract.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/abstract.cpp`
Extensive semantic suite for abstract classes: `__is_abstract`, object/array/parameter/return prohibitions, implicit overriding of pure virtual destructor/assignment, template instantiation cases, virtual-base init warnings, static inline members, friend definitions, and deleted/member access interactions. This is a core Sema policy file, so risks center on diagnostic wording and the cost of abstractness checks in dependent contexts.
