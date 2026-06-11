# Research: sources/llvm-project/clang/test/CodeGenCXX/destructor-crash.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-crash.cpp`
Purpose: crash regression for a union member containing a subobject with a destructor, inside a class with a user-declared noexcept destructor. Important symbols are `A`, `B`, `C`, and `C::~C() noexcept`. No checks; successful emission is the goal.
