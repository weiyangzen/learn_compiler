# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bfscale.c

Source group: `group-005115-888420f3aefd`
Grouped report: `Docs/researches/groups/group-005115-888420f3aefd_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_bfscale.c`
- Purpose: tests bf16 scale intrinsics analogous to the multiply tests, using integer exponent/control vectors.
- Important symbols/configuration: same overloaded macro pattern and optimization pipeline as `acle_sme2_bfmul.c`; functions return x2/x4 bf16 tuples and are `__arm_streaming`.
- Dependencies: `<arm_sme.h>` with `svbfloat16x{2,4}_t`, `svint16_t`, `svint16x{2,4}_t`; LLVM intrinsics `llvm.aarch64.sve.fscale.single.x{2,4}.nxv8bf16` and `fscale.x{2,4}.nxv8bf16`.
- Integration role: validates mixed-type tuple lowering where data tuples are bf16 and scaling operands are signed 16-bit vectors or tuples.
- Risks: same as the multiply file: broad ABI/lowering coverage, but little behavioral depth beyond signature mapping.
- Study notes: use this together with `bfmul` to see the consistent tuple ABI pattern across different SVE builtins.
