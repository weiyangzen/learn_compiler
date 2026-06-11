# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_n.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2-intrinsics/acle_sve2_imm_n.cpp`
Negative immediate-range test for scalar shift/rotate/count-style `_n` SVE2 intrinsics. The file groups legal domains by element width (`[0,7]`, `[1,8]`, `[0,15]`, `[1,16]`, `[0,31]`, `[1,32]`, `[0,63]`, `[1,64]`) and checks predicated `_x/_z/_m` forms plus narrowing/insert/xar instructions via `SVE_ACLE_FUNC`. It depends on `<arm_sve.h>` and Clang’s immediate-argument validators; study note: the grouping mirrors element bit-width and is useful for tracing how frontend range rules are derived.
