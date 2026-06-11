# Research: sources/llvm-project/clang/test/CodeGen/exceptions-seh-nested-finally.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-nested-finally.c`
Purpose: regression that nested SEH finally helpers reuse the enclosing frame pointer instead of recomputing it. `main` is simple; integration role is correct helper chaining via `?fin$0@0@main@@` -> `?fin$1@0@main@@`.
