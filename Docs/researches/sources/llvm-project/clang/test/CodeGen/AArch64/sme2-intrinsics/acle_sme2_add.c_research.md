# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_add.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_add.c`
- Purpose: tests SME2 add/write and ZA-accumulate ACLE intrinsics over multi-vector tuple forms.
- Important symbols/configuration: `SVE_ACLE_FUNC` supports overloaded/non-overloaded spellings via `SVE_OVERLOADED_FORMS`; `RUN` lines enable `+sme2`, `+sme-i16i64`, `+sme-f64f64`, run C/C++, and optimize with `mem2reg,instcombine,tailcallelim`. Functions are `__arm_streaming __arm_inout("za")`.
- Dependencies: `<arm_sme.h>` tuple types like `svint32x2_t`, `svuint64x4_t`, `svfloat32x4_t`; LLVM intrinsics such as `llvm.aarch64.sme.add.write.single.za.vg1x{2,4}.*`, `add.write.za.vg1x{2,4}.*`, and `add.za{32,64}.vg1x{2,4}.*`.
- Integration role: validates lowering for three families: single-multi “write single”, multi-multi “write”, and pure accumulation into ZA, across signed/unsigned/integer/float forms and x2/x4 tuples.
- Risks: coverage is selective to 32/64-bit lanes and chosen feature flags; correctness hinges on exact tuple coercion order in IR, so ABI or aggregate-lowering changes can break many checks.
- Study notes: `single` variants pass tuple lanes plus one scalar vector operand; `multi` variants pass tuple lanes from both operands; pure `svadd_za*` variants omit the second source tuple and accumulate directly into ZA slices.
