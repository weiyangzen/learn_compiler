# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-parameter.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-parameter.c`
Purpose: checks parameter-level `btf_decl_tag` becomes `DILocalVariable.annotations`. Important symbols are `struct t1`, function `foo`, and parameter `arg`. Integration role is debug metadata on formal parameters; risk is attaching tags to the pointee type instead of the parameter variable.
