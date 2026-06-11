# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attributed-stmt.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attributed-stmt.c`
Checks loop line attribution when the loop carries a statement attribute (`#pragma nounroll`). The important integration point is that attributed statements still propagate the user source line to branches and loop metadata.
