# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tsmul.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tsmul.c`
- Purpose: tests floating-point “times signed magnitude?” style `svtsmul` ACLE lowering for f16/f32/f64 with integer companion vectors.
- Important symbols/config: minimal setup with `SVE_ACLE_FUNC`; no SME-specific path; one function per FP width.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftsmul.x.*`.
- Integration role: ensures Clang chooses the typed `.x` `ftsmul` intrinsics and preserves the integer-vector second operand width.
- Risks: very narrow coverage; no predicates, immediates, or diagnostics. If semantics depend on special FP edge cases, this file will not catch them.
- Study notes: the signature pattern is FP vector + unsigned integer vector of matching lane width, returning FP vector; the IR names encode FP width while the integer operand type stays visible in the function signature.
