# Research: sources/llvm-project/clang/test/Misc/cc1as-split-dwarf.s

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/cc1as-split-dwarf.s`
- Purpose/integration: tests split DWARF from `cc1as`, ensuring base object and `.dwo` output are partitioned correctly.
- Risks/study notes: important for debug artifact layout; checks actual section placement rather than just option acceptance.
