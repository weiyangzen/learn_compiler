# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnb.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subhnb.c`
- Purpose: Tests `svsubhnb` widening-subtract-and-narrow-bottom intrinsics, including vector-vector and vector-scalar (`_n_`) forms.
- Important symbols/config: Signed and unsigned aliases share the same `subhnb` IR family; scalar forms are splatted with `insertelement` + `shufflevector`.
- Dependencies: `arm_sve.h`, SVE2 target, LLVM `subhnb` intrinsics, `FileCheck`.
- Integration role: Confirms the ACLE frontend lowers “subtract high narrow bottom” operations to the correct narrowing IR across widths `16->8`, `32->16`, `64->32`.
- Risks: No top-half merge operand here, so it only covers the simpler half-producing form; range/overflow behavior is not runtime-tested.
- Study notes: Compare with `subhnt.c`; the `b`/`t` suffix split follows the same bottom/top pattern used elsewhere in SVE2.
