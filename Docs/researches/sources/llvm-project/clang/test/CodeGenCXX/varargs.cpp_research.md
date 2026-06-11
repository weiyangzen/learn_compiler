# Research: sources/llvm-project/clang/test/CodeGenCXX/varargs.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/varargs.cpp`
Purpose: verify ordinary C++ varargs lowering. `test0::test1(...)` must stay variadic in IR even if `va_start` is impossible, and `test1::foo(...)` shows small aggregate `A` copied/loaded into the vararg call slot. Study note: the optimizer warning avoidance mentioned in the comment explains why true varargs IR matters.
