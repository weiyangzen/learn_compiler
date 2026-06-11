# Research: sources/llvm-project/clang/test/FixIt/fixit-bool.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-bool.cpp`
Minimal regression for `-Wint-in-bool-context` fix-its under C++26. It expects `bool t1 = x << x;` to receive edits wrapping the shift in parentheses and comparing `!= 0`. Study note: the diagnostic is about preserving truthiness semantics, not changing the underlying shift.
