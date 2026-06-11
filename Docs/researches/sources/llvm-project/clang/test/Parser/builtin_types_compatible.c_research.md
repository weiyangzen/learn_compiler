# Research: sources/llvm-project/clang/test/Parser/builtin_types_compatible.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/builtin_types_compatible.c`
Purpose: tests `__builtin_types_compatible_p` and `__builtin_choose_expr` parsing/sema in C. It uses `typeof`, macro dispatch, struct-vs-scalar mismatches, constant-expression requirements, and GCC-compatibility static assertions around qualifiers and array types. Integration role is GNU builtin constant-expression semantics.
