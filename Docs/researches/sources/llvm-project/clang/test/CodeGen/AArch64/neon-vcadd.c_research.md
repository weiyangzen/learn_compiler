# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-vcadd.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-vcadd.c`
- Purpose: minimal smoke test for complex-add NEON intrinsics with 90-degree and 270-degree rotation modifiers.
- Configuration: requires `+neon`, `+v8.3a`, and `+fullfp16`; checks are plain `FileCheck` on emitted LLVM IR without extra optimization passes.
- Important symbols: `foo*_rot90` and `foo*_rot270` functions; expected LLVM intrinsics are `llvm.aarch64.neon.vcadd.rot90.*` and `rot270.*` for `f16`, `f32`, and `f64` vector widths.
- Dependencies: `<arm_neon.h>` and architecture support for the complex arithmetic extension set introduced around Armv8.3-A.
- Integration role: confirms that ACLE wrappers map straight to the dedicated LLVM intrinsics instead of decomposing into scalar/vector arithmetic.
- Risks: weak functional coverage because results are unused and only intrinsic calls are checked; no lane/immediate variants here.
- Study notes: useful as the simplest reference file for `vcadd` naming conventions before reading the much larger `vcmla` coverage.
