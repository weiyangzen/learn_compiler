# Research: sources/llvm-project/clang/test/Sema/warn-main.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-main.c`
Exercises special rules for `main`: not `static`, not `inline`, not `_Noreturn`, and not variadic. `CHECK` lines validate removal fix-its for forbidden specifiers, and one case also demonstrates the normal “noreturn should not return” warning. This is a policy/regression test for semantic restrictions on the program entry point.
