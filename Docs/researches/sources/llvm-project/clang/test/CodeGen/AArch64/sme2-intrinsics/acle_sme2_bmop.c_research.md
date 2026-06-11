# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bmop.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bmop.c`
- Purpose: checks SME2 bitwise matrix outer-product intrinsics `svbmopa_*` and `svbmops_*`.
- Important symbols/configuration: `SVE_ACLE_FUNC` supports overloaded forms; functions are `__arm_streaming __arm_inout("za")` and hardcode ZA tile index `3`.
- Dependencies: `<arm_sme.h>` predicates `svbool_t`, data vectors `svuint32_t`/`svint32_t`; LLVM uses `llvm.aarch64.sve.convert.from.svbool.nxv4i1` to narrow predicates and then `llvm.aarch64.sme.bmopa.za32.nxv4i32` / `bmops.za32.nxv4i32`.
- Integration role: validates that matrix bit operations correctly combine predicate conversion, ZA index immediate passing, and signed/unsigned vector typing.
- Risks: only ZA32, tile `3`, and 32-bit element forms are covered; semantic difference between `bmopa` and `bmops` is checked only by intrinsic name.
- Study notes: this is a good minimal example of SME2 intrinsics that consume two independent predicates and two data vectors.
