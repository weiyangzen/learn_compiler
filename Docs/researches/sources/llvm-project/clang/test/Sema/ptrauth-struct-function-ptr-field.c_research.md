# Research: sources/llvm-project/clang/test/Sema/ptrauth-struct-function-ptr-field.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-struct-function-ptr-field.c`
Parser regression for a struct field declared as a ptrauth-qualified function pointer. The expected result is a parse error at field syntax, so this is guarding an edge case in declarator parsing rather than semantics.
