# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/simple.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/simple.cpp`
Purpose: C++ version of `simple.c`, plus a negative case proving a class member named `main` does not receive special treatment. Integration role: verifies startup-parameter tainting is restricted to the true translation-unit entrypoint, not arbitrary methods or namespace members. Risk is name-based overmatching. The member-function control case is as important as the positive top-level case.
