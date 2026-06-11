# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-counted-by-debug-info.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-counted-by-debug-info.c`
Checks that a flexible array member marked `__counted_by` still appears as an unsized array (`DISubrange(count: -1)`) in debug info. It is a good reminder that `counted_by` affects semantics/tooling, but not the fundamental debug array bound encoding here.
