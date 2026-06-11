# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-similar-type.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-similar-type.c`
Checks that similar-looking pointer fields `a` and `b` retain distinct ordered BTF tag lists (`tag1/tag3` vs `tag2/tag4`). It guards annotation preservation and non-merging of otherwise structurally similar types.
