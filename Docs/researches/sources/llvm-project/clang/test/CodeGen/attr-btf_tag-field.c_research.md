# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-field.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-field.c`
Purpose: validates `btf_decl_tag` on ordinary and bitfield struct members. Important symbols are `struct t1::a`, `struct t2::b`, and functions `foo`, `foo2`; checks target `!DIDerivedType(... annotations: ...)`. Integration role is field-level debug info; risk is missing annotations on bitfields or normal members.
