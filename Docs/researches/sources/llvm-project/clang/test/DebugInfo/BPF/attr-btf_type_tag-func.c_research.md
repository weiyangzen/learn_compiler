# Research: sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_type_tag-func.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/attr-btf_type_tag-func.c`
Purpose: checks BTF type-tag annotations on pointer layers in function return/parameter types, in both GNU-attribute and C++11 attribute spellings. Key symbol is `foo(int __tag1 * __tag2 *arg)` and nested pointer `!DIDerivedType` metadata. Risk/study: pointer-layer attribution order matters; this is guarding exact tag placement.
