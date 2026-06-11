# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bfmul.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bfmul.c`
- Purpose: verifies lowering of bf16 multi-vector multiply intrinsics, both “single” and tuple-by-tuple forms.
- Important symbols/configuration: `SVE_ACLE_FUNC` collapses to either bare overloaded name or suffixed name; enabled with `+sme2 +sve-bfscale`; returns tuple aggregates from functions marked `__arm_streaming`.
- Dependencies: `<arm_sme.h>` types `svbfloat16x2_t`, `svbfloat16x4_t`, `svbfloat16_t`; LLVM intrinsics `llvm.aarch64.sve.fmul.single.x{2,4}.nxv8bf16` and `fmul.x{2,4}.nxv8bf16`.
- Integration role: checks ABI/lowering for tuple-returning SVE/SME2 ACLE functions, including aggregate return shape and per-lane coercion.
- Risks: despite living under SME2 tests, the checked intrinsics are `llvm.aarch64.sve.*`; the file therefore validates frontend exposure and lowering shape, not explicit ZA state behavior.
- Study notes: the main distinction is operand shape: `single` multiplies every lane-tuple element by one bf16 vector, while non-`single` pairs tuple lanes elementwise.
