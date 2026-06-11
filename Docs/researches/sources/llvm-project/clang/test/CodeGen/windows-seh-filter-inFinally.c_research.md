# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-filter-inFinally.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-filter-inFinally.c`
SEH filter-in-finally regression checking `llvm.eh.recoverfp/localrecover` can access outer locals from a filter nested inside a finally helper. `main` and the generated `fin$...` helper form the scenario; integration role is correct frame recovery across nested SEH regions.
