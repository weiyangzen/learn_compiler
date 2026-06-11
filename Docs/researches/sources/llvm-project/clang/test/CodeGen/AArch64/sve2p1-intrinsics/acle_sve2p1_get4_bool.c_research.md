# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_get4_bool.c

Source group: `group-005157-7c71fadce08c`
Grouped report: `Docs/researches/groups/group-005157-7c71fadce08c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_get4_bool.c`
Purpose: same as `get2_bool`, but extracts from `svboolx4_t` at indices `0`, `1`, and `3`. Important notes are the `MODE_ATTR` macro and the comment explaining Clang’s coercion of the struct parameter into multiple LLVM parameters before rebuilding an aggregate. Dependencies are `arm_sve.h` and SVE2.1/SME2 test combinations; integration role is tuple ABI regression coverage for the 4-element boolean aggregate case. Risks: field ordering, extract index handling, and streaming-mode ABI consistency. Study note: the embedded comments are part of the research value here because they document expected frontend ABI lowering strategy.
