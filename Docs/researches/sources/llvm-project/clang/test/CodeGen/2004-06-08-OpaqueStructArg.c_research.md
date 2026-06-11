# Research: sources/llvm-project/clang/test/CodeGen/2004-06-08-OpaqueStructArg.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-06-08-OpaqueStructArg.c`
Purpose: regression for opaque struct mentioned in parameter type but not completed. Important symbols are `struct fu; void foo(struct fu);` and `foo;` expression in `bar`; risk is opaque-value type handling.
