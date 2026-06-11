# Research: sources/llvm-project/clang/test/CodeGen/init-with-member-expr.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/init-with-member-expr.c`
Purpose: simple initializer test for taking the address of a struct member in a global initializer, plus a local const array-of-struct initialization used in a call. Symbols are `struct test`, extern `t`, global `b = &t.a`, typedef `mark_header_t`, `foo`, and `is_rar_archive`. Dependencies are constant-expression evaluation for member addresses and aggregate literal initialization. Integration role is basic initializer lowering stability.
