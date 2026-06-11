# Research: sources/llvm-project/clang/test/Sema/stack_protector_ignore.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/stack_protector_ignore.c`
Attribute applicability test for `stack_protector_ignore`. It warns on globals, functions, and local statics, accepts ordinary local variables, and rejects bogus arguments. Integration role is local-variable-only attribute enforcement.
