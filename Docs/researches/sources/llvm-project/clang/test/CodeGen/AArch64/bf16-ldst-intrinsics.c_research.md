# Research: sources/llvm-project/clang/test/CodeGen/AArch64/bf16-ldst-intrinsics.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-ldst-intrinsics.c`
Purpose: exhaustive CodeGen coverage for AArch64/Arm BF16 NEON load/store intrinsics, including scalar-vector loads, lane loads/stores, dup forms, tuple `x2/x3/x4` forms, and structured `ld2/ld3/ld4` and `st2/st3/st4`.
Important symbols/configuration: `arm_neon.h`; `+neon +bf16`; dual RUN lines for `aarch64` and `armv8.6a-arm-none-eabi`; separate `CHECK64`/`CHECK32` expectations. Functions are thin wrappers such as `test_vld1_bf16`, `test_vld2_lane_bf16`, `test_vst4q_lane_bf16`.
Dependencies/integration role: validates Clang lowering to either plain LLVM loads/stores or target intrinsics like `@llvm.aarch64.neon.ld*` and `@llvm.arm.neon.vld*/vst*`. It also captures ABI differences: AArch64 returns structured BF16 tuples directly, while 32-bit Arm often coerces them through integer vectors with `bitcast`/`insertvalue`.
Risks/study notes: very brittle to IR-shape changes because checks pin exact `extractvalue`, `insertvalue`, `bitcast`, and lane index behavior. Lane coverage is example-based, not exhaustive; the commented-out invalid lane in `test_vld3q_lane_bf16` hints this file is also documenting bounds expectations.
