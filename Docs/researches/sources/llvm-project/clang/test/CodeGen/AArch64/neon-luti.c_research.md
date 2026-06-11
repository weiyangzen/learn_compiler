# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-luti.c

Source group: `group-005109-ea40950039cd`
Grouped report: `Docs/researches/groups/group-005109-ea40950039cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-luti.c`
- Purpose: CodeGen coverage for AArch64 NEON LUTI intrinsics, especially `vluti2_*` and `vluti4q_*`, across byte, halfword, `f16`, `bf16`, and polynomial element types.
- Important symbols/configuration: `REQUIRES: aarch64-registered-target`; `RUN` lines enable `+neon +lut +bf16`; checks target `llvm.aarch64.neon.vluti2.lane/laneq.*` and `llvm.aarch64.neon.vluti4q.lane/laneq.*`, including `.x2` tuple forms.
- Dependencies: `arm_neon.h` provides the builtin wrappers; FileCheck asserts exact IR; some cases depend on aggregate ABI lowering like `[2 x <8 x i16>]` plus `extractvalue`.
- Integration role: Verifies that Clang picks the right LLVM intrinsic variant for source vector width, source element type, lane vs laneq form, and tuple inputs such as `uint16x8x2_t`.
- Risks/study notes: Coverage is only for valid immediates and successful lowering, not diagnostics; the repeated matrix is good for regression catching but easy to break with copy/paste mismatches; worth studying the type suffix changes in intrinsic names like `v16i8.v8i8` vs `v8bf16.v4bf16`.
