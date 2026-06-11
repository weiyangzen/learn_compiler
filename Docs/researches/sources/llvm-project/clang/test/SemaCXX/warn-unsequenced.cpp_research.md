# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsequenced.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsequenced.cpp`
Main `-Wunsequenced` semantic test matrix, split by `cxx11` and `cxx17` expectations. It covers builtins, overloaded operators, short-circuiting, comma/conditional expressions, template instantiation, member/bitfield/union/reference edge cases, structured bindings, and value categories. Risks/study notes are embedded as TODO/FIXME markers for known false negatives around aliases, unions, and some member identity tracking.
