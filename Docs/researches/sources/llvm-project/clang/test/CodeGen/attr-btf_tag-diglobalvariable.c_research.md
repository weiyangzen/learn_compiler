# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-diglobalvariable.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-diglobalvariable.c`
Purpose: checks `btf_decl_tag` propagation onto `DIGlobalVariable` metadata for defined globals, including tags distributed between `extern` and definition. Important symbols are `g1`-`g4`. Integration role is debug metadata emission for globals; risk is only honoring tags on one declaration or dropping merged annotations at the definition.
