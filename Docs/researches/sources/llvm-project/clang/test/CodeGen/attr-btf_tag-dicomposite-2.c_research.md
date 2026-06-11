# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite-2.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-dicomposite-2.c`
Purpose: negative coverage showing forward-declared tagged composite types do not necessarily produce visible `annotations` in the checked IR for the use site shown. Important symbols are tagged `struct t1` and `foo`. Integration role is BTF debug-info annotation emission boundaries; study note is that this file complements the positive composite tests by showing absence of annotations in this specific incomplete-type pattern.
