# Research: sources/llvm-project/clang/test/CodeGenCXX/override-layout-virtual-base.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-virtual-base.cpp`
Purpose: checks virtual-base layout dumping under MS compatibility, including overridden placement of vbptr/vftable and empty bases. Important symbols: `S1`-`S5`, especially `S2` and `S3` with virtual `S1` base. Dependencies/integration: external override file, both simple and full layout dumps. Risks/study notes: demonstrates difference between non-virtual size (`nvsize`) and final object size when virtual bases are present.
