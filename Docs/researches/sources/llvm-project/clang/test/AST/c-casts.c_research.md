# Research: sources/llvm-project/clang/test/AST/c-casts.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/c-casts.c`
C-only AST-dump regression for implicit and explicit pointer casts, especially qualifier-dropping `NoOp` casts and `char*` to `void*` `BitCast`s. It intentionally distinguishes C behavior from C++ behavior and is useful when touching `CheckAssignmentConstraints` or scalar-cast preparation.
