# Research: sources/llvm-project/clang/test/DebugInfo/Generic/artificial.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/artificial.c`
Verifies an inline function declared `__attribute__((artificial))` carries `DIFlagArtificial` in its `DISubprogram`. This maps a source attribute directly into debug metadata.
