# Research: sources/llvm-project/clang/test/DebugInfo/Generic/257-args.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/257-args.c`
Regression test for handling very large argument indices, specifically that arguments 255, 256, and 257 still get correct `DILocalVariable(arg: N)` metadata. It guards against off-by-one or storage-width limits in arg numbering.
