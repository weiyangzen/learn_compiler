# Research: sources/llvm-project/clang/test/CodeGenCXX/invariant.group-for-vptrs.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/invariant.group-for-vptrs.cpp`
- Purpose: checks `!invariant.group` metadata and laundering around vptr loads/stores under `-fstrict-vtable-pointers`.
- Important symbols/config: classes `A/D`, anonymous-namespace `B/C`, functions `testExternallyVisible`, `testInternallyVisible`, and constructor definitions.
- Dependencies/integration: x86_64 Linux, `-O1 -disable-llvm-passes`; validates both call-site loads and constructor vptr stores.
- Risks/study notes: optimization/correctness test for devirtualization assumptions; laundering in derived ctors is the subtle piece.
