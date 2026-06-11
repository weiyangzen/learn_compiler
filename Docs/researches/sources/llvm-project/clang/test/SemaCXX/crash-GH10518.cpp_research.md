# Research: sources/llvm-project/clang/test/SemaCXX/crash-GH10518.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/crash-GH10518.cpp`
Purpose: crash regression for invalid specialization syntax `class B<int>` on a primary class template plus dependent-base inheritance. Diagnostics are intentionally loose (`0-1` matches) because the real value is non-crash recovery. Integration role is parser/template recovery.
