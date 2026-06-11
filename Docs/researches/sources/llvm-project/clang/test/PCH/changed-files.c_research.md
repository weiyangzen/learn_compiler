# Research: sources/llvm-project/clang/test/PCH/changed-files.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/changed-files.c`
Purpose: disabled/XFAIL regression documenting that using a PCH after its source header changed should report “modified”. Important symbols are macro uses `m0`/`m1` and shell script manipulating header contents. Dependencies/integration: PCH validation against source file changes. Risk/study note: comments note flaky stderr behavior on Windows; the test currently serves as documentation more than active coverage.
