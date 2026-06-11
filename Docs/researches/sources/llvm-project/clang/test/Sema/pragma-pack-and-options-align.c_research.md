# Research: sources/llvm-project/clang/test/Sema/pragma-pack-and-options-align.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-and-options-align.c`
Checks that `#pragma pack` and Apple `#pragma options align` share one stack. It mixes `push/pop` with `align=natural/native/power/reset` and validates resulting sizes plus empty-stack warnings. Study this for shared implementation state across two pragma families.
