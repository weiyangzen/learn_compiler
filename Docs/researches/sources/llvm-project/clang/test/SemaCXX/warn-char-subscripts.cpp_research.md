# Research: sources/llvm-project/clang/test/SemaCXX/warn-char-subscripts.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-char-subscripts.cpp`
Purpose: checks `-Wchar-subscripts` both for `array[subscript]` and commuted `subscript[array]`, with template instantiation. Important symbols are templates `t1`, `t2`, and `test()`. Integration role is subscript-type warning logic. Study note: instantiation notes prove the warning is template-delayed.
