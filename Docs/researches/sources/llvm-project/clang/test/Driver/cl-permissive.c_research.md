# Research: sources/llvm-project/clang/test/Driver/cl-permissive.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-permissive.c`
- Purpose: validates `/permissive` and `/permissive-` presets.
- Key coverage: `/permissive` enables `-fno-operator-names` and delayed template parsing; `/permissive-` removes them; `/Zc:twoPhase` can still override the template-parsing part.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: shows that `/permissive` is a bundle of behaviors, not a single flag.
