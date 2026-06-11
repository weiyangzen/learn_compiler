# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_set4_bool.c

Source group: `group-005159-ad1d4447f4a7`
Grouped report: `Docs/researches/groups/group-005159-ad1d4447f4a7_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_set4_bool.c`
- Purpose: same tuple-update coverage as `set2_bool`, but for four-lane boolean tuples `svboolx4_t`.
- Important symbols/config: tests replacement at indices `0`, `1`, and `3`; uses the same overloaded-form macro and streaming `ATTR`.
- Dependencies: `arm_sve.h`; LLVM `insertvalue` chains over a 4-element aggregate.
- Integration role: checks frontend lowering of larger SVE boolean tuple updates and stable ABI coercion ordering of tuple members.
- Risks: index `2` is not covered; test is IR-structure-specific rather than semantic-only.
- Study notes: useful to compare against `set2_bool` for aggregate layout scaling from x2 to x4.
