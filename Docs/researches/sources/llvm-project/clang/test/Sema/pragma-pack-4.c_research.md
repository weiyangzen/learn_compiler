# Research: sources/llvm-project/clang/test/Sema/pragma-pack-4.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-4.c`
ABI/layout regression test combining `#pragma pack(4)` with stronger per-field `aligned(8)` attributes. The final `sizeof(struct s1) % 64 == 0` assertion checks aggregate layout composition. Risk area is interaction between global pack limits and explicit alignment attributes.
