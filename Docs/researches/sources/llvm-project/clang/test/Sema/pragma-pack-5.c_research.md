# Research: sources/llvm-project/clang/test/Sema/pragma-pack-5.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-5.c`
Bitfield-focused pack regression for `#pragma pack(2)` on x86_64 Darwin. It uses `sizeof` and `offsetof` checks to lock down zero-width bitfield behavior and placement of following members. This is an ABI-sensitive layout test.
