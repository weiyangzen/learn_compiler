# Research: sources/llvm-project/clang/test/CodeGenCXX/override-layout-ms.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout-ms.cpp`
Purpose: checks MS record layout dumping with and without an override file, emphasizing empty-base handling and multiple vfptr-bearing bases. Important symbols: `E1`, `E2`, `Mid`, `Combine`, `VB1`, `VB2`, `Combine2`. Dependencies/integration: `%S/Inputs/override-layout-ms.layout`, `-fms-compatibility`, full `-fdump-record-layouts`. Risks/study notes: verifies ABI-facing empty-base coalescing and base ordering.
