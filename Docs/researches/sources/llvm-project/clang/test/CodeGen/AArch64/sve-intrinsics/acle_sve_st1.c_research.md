# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1.c

Source group: `group-005141-da53a4311948`
Grouped report: `Docs/researches/groups/group-005141-da53a4311948_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_st1.c`
- Purpose: broad regression coverage for ordinary `svst1*`, `svst1_vnum*`, and many scatter-store variants over scalar, vector-base, offset, and index addressing modes.
- Important symbols/configuration: `MODE_ATTR` toggles `__arm_streaming`; `SVE_ACLE_FUNC` supports overloaded forms; scatter tests are excluded under `__ARM_FEATURE_SME`; runs use `instcombine` in addition to `mem2reg`/`tailcallelim`, and `-fclang-abi-compat=latest`.
- Codegen pattern under test: plain stores map to `llvm.masked.store.*`; wider predicates are narrowed with `llvm.aarch64.sve.convert.from.svbool.*`; `vnum` addressing computes byte offsets using `llvm.vscale.i64()`, shifts, and `getelementptr`; scatter forms map to distinct intrinsics for scalar-offset, signed-offset (`sxtw`), unsigned-offset (`uxtw`), and index addressing.
- Dependencies/integration: covers signed/unsigned ints, floats, `mfloat8`, and `bfloat16`, making this a central ACLE store-lowering matrix for AArch64 SVE.
- Risks/study notes: this file is sensitive to element-size scaling and address calculation rules; the `shl` constants and intrinsic name suffixes encode ABI-relevant semantics, so mistakes here would imply silently wrong memory addresses or data layout.
