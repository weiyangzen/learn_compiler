# Research: sources/llvm-project/clang/test/PCH/suspicious-pragma-pack.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/suspicious-pragma-pack.c`
Purpose: verifies that an unterminated `#pragma pack(push, ...)` stored in a PCH still yields the end-of-file warning when the file is consumed. The first phase pushes pack state; the second phase changes pack without popping, and the diagnostic references the original push location. Integration role is pack-stack lifetime across PCH.
