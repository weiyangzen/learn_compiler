# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_st1.c

Source group: `group-005114-6ce2ed13816e`
Grouped report: `Docs/researches/groups/group-005114-6ce2ed13816e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_st1.c`
- Purpose: tests lowering of ZA-to-memory store intrinsics `svst1_*` for horizontal and vertical stores.
- Important symbols/configuration: includes `<arm_sme.h>`; RUN lines compile C and C++ with `+sme`; every wrapper is `__arm_streaming __arm_in("za")`.
- Dependencies: FileCheck matches `@llvm.aarch64.sme.st1b/h/w/d/q.{horiz,vert}.p0`; wider element sizes again depend on SVE predicate narrowing from `svbool_t`.
- Integration role: confirms Clang maps ACLE store entry points to the correct intrinsic family for `za8/16/32/64/128`, preserves slice selector immediates, and emits slice-base arithmetic in IR.
- Study notes: `za128` uses `st1q` with a `<vscale x 1 x i1>` predicate; smaller widths use `st1b/h/w/d`. The second call in each helper intentionally exercises a nonzero tile selector or adjusted slice base.
- Risks: coverage is narrow by design. It does not test address alignment, aliasing, or runtime memory effects, only frontend lowering shape.
