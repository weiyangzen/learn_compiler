# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram.c`
Purpose: checks `btf_decl_tag` on function definitions, including cases where tags are spread across prototype and definition declarations. Important symbols are `foo`, `foo2`, `foo3`, `foo4`. Integration role is `DISubprogram` annotation merging; risk is only keeping tags from the definition or only from the first prototype.
