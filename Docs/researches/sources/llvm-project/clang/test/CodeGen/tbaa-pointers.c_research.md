# Research: sources/llvm-project/clang/test/CodeGen/tbaa-pointers.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-pointers.c`
Purpose: compares default pointer TBAA against `-no-pointer-tbaa` for multi-level pointers, const/volatile qualifiers, struct pointers, VLA parameters, typedef’d anonymous structs, and `void **`. Functions from `p2unsigned` through `void_ptrs` demonstrate the generated `p1/p2/p3/p4` alias nodes and fallback to generic `any pointer` when disabled. Risk is either over-precise pointer aliasing or losing qualifier/type layering unexpectedly.
