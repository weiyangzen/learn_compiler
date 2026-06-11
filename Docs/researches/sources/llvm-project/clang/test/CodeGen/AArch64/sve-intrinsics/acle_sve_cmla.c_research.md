# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmla.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmla.c`
- Purpose: broad regression for complex multiply-add intrinsics `svcmla` and lane forms `svcmla_lane`.
- Important symbols/config: exercises legal rotation immediates `0/90/180/270`; `_z/_m/_x` modes for `f16/f32/f64`; lane forms additionally validate lane index encoding (`0/3` for f16, `0/1` for f32).
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.fcmla.*`, `fcmla.lane.*`, `convert.from.svbool`.
- Integration role: validates both masked vector forms and unpredicated lane forms, making this file important for immediate-operand parsing and overload resolution.
- Risks: immediate legality is a key failure mode; wrong constant emission could pass type checking but change semantics. Lane tests are sparse and only cover a subset of legal values.
- Study notes: lane forms are especially useful because they bypass predicate conversion and expose the pure immediate ABI of the intrinsic.
