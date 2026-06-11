# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-tmp.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-scope-tmp.cpp`
Purpose: non-exception twin of the previous file, confirming ordinary destructor cleanups for temporaries and local objects. Important configuration is the absence of exception flags, and the central assertion is that CIR emits `cleanup normal` instead of `cleanup all` while preserving the same body-vs-empty-body distinction. Dependencies/integration: CIR-only FileCheck coverage of cleanup-scope syntax and destructor emission. Risks/study notes: useful paired reading with the EH variant because the delta isolates exception-mode policy rather than general cleanup lowering.
