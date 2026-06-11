# Research: sources/llvm-project/clang/test/AST/absurdly_big_struct.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/absurdly_big_struct.cpp`
- Purpose: negative AST/Sema test that a struct whose size exceeds Clang’s maximum object-size limit is rejected cleanly. It also references `sizeof` members/arrays afterward to ensure the diagnostic path is stable.
- Important symbols are `struct a` with two `1ull<<60` arrays, global `z[1]`, and `x()/x2()/x3()/x4()`. Integration role is large-object limit enforcement; risk is overflow/crash in layout computation.
