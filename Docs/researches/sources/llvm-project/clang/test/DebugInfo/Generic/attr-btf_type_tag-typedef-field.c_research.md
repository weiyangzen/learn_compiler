# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-typedef-field.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-btf_type_tag-typedef-field.c`
Exercises BTF tags through nested typedefs and multi-level pointers in struct field `a` and function-pointer typedef field `b`. The study note is that annotations sit on the specific pointer layers, not on the underlying typedef name alone.
