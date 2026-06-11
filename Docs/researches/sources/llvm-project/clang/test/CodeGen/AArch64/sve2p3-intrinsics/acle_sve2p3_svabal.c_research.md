# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_svabal.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p3-intrinsics/acle_sve2p3_svabal.c`
Purpose: verifies widening absolute-difference accumulate intrinsics `svabal` for signed and unsigned inputs, including vector-vector and vector-scalar (`_n_`) forms. Width ladders covered are 8->16, 16->32, and 32->64.

Important symbols/configuration: this file requires `+sve2` in addition to `+sve2p3` for the SVE path; `ATTR` and `SVE_ACLE_FUNC` manage streaming and overloaded names. Checked LLVM intrinsics are `llvm.aarch64.sve.{s,u}abal.nxv*`, and scalar forms are expanded through splat vectors with `insertelement`/`shufflevector`.

Dependencies/integration: depends on `<arm_sve.h>` and on Clang’s scalar expansion logic for ACLE scalar operands. It broadens the SVE2.3 coverage beyond pure arithmetic/predicate operations into widening accumulate patterns.

Risks/study notes: signed and unsigned paths differ only by intrinsic prefix, so the study value is mostly in type progression and scalar splat lowering. The RUN matrix explicitly treats SME2.3 as an alternative enabling path, which matters for feature-gating research.
