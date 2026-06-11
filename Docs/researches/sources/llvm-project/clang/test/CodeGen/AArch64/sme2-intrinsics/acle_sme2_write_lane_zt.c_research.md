# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_write_lane_zt.c

Source group: `group-005120-0f651f0c2ccc`
Grouped report: `Docs/researches/groups/group-005120-0f651f0c2ccc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_write_lane_zt.c`
Purpose: Tests SME2 ZT0 write operations, both per-lane (`svwrite_lane_zt_*`) and whole-register alias forms (`svwrite_zt_*`), including the `sme-lutv2` feature requirement.

Important symbols/configuration: `RUN` lines require `+sme`, `+sme2`, and `+sme-lutv2`; functions use `__arm_inout("zt0")` for lane writes and `__arm_out("zt0")` for whole-register writes. Lowering is checked against `llvm.aarch64.sme.write.lane.zt.*` and `llvm.aarch64.sme.write.zt.*`.

Dependencies/integration: Exercises Clang’s handling of ZT state attributes and immediate lane operands for scalable vector types from 8-bit through 64-bit, including float and bfloat types. This is distinct from ZA tests because the state object is `zt0`, not `za`.

Risks: Several function names do not match the actual lane immediate being passed or asserted, e.g. `_u16_3` passes lane `1`, `_u64_0` asserts lane `1`, and `_f32_0` asserts lane `2`; this makes names unreliable as documentation. There is also a visible naming typo `test_write__zt_f64` with a doubled underscore. These issues do not necessarily break CodeGen coverage but they reduce readability and auditability.

Study notes: Good file for studying attribute differences between destructive output (`__arm_out("zt0")`) and read-modify-write state (`__arm_inout("zt0")`). The lane forms demonstrate that the lane index is encoded as an immediate integer in the LLVM intrinsic call.
