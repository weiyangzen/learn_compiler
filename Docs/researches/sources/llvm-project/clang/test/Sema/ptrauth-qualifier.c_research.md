# Research: sources/llvm-project/clang/test/Sema/ptrauth-qualifier.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/ptrauth-qualifier.c`
Broad semantic suite for the `__ptrauth` type qualifier in C23 mode. It checks feature macros, valid/invalid qualifier forms, redeclaration mismatches, `_Generic` behavior, pointer-auth qualification propagation through typedefs and pointers-to-pointers, non-trivial-to-copy unions/structs, and bans on parameter/return qualification. This is the main front-end contract for ptrauth-qualified types.
