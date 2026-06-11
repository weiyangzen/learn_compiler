# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-var.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-var.c`
Verifies BTF type tags on a deeply qualified multi-level global pointer `g`, with distinct tag sets on each pointer level plus `const`/`volatile` layering. This is a strong regression test for preserving annotation placement through derived-type stacks.
