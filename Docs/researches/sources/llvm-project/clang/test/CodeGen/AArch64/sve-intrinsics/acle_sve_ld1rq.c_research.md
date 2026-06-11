# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1rq.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ld1rq.c`
- Purpose: Verifies `svld1rq_*` lowering for replicate-quadword-style loads across integer, float, bf16, and mf8 element types.
- Important symbols/config: `MODE_ATTR` enables SME streaming attribute; overloaded/non-overloaded macro; RUN lines test SVE IR and SVE/SME assembly acceptance.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.ld1rq.*`, and `convert.from.svbool.*`.
- Integration role: Ensures the ACLE `ld1rq` family maps directly to the backend intrinsic family for each element width and type.
- Risks: As with `ld1ro`, checks are exact intrinsic-shape checks, so backend canonicalization changes would require updates even if semantics stay constant.
- Study notes: Together with `ld1` and `ld1ro`, this file rounds out three distinct load-lowering patterns: generic masked load, read-only replicate load, and replicate-quadword load.
