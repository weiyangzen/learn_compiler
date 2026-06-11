# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-vcadd.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vcadd.c`
- Purpose: Tests complex-add NEON intrinsics with 90-degree and 270-degree rotation for FP16 and FP32 vector sizes.
- Important symbols/config: `vcadd_rot90_*`, `vcaddq_rot90_*`, `vcadd_rot270_*`, `vcaddq_rot270_*`; target requires Armv8.3-A and `+fullfp16`.
- Dependencies: `<arm_neon.h>`; LLVM intrinsics `llvm.arm.neon.vcadd.rot90.*` and `llvm.arm.neon.vcadd.rot270.*`.
- Integration role: Ensures Clang preserves the rotation variant explicitly in IR, which is important for complex arithmetic instructions rather than synthesizing from primitive shuffles/adds.
- Risks: The local `result` variables are unused, so the test relies entirely on the intrinsic call surviving through `sroa`; broader semantic behavior is not checked.
- Study notes: This file is a compact illustration of NEON complex-arithmetic intrinsics being first-class IR operations.
