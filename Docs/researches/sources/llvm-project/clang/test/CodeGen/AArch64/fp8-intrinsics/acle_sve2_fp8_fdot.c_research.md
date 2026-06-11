# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_fdot.c

Source group: `group-005105-63819c5586e2`
Grouped report: `Docs/researches/groups/group-005105-63819c5586e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_fdot.c`
- Purpose: CodeGen coverage for FP8 dot-product intrinsics producing `f32` or `f16` accumulators, including vector, scalar-broadcast (`_n_`), and lane forms.
- Important symbols/configuration: Requires `+fp8dot2 +fp8dot4` for SVE runs, and `+ssve-fp8dot2 +ssve-fp8dot4` in SME-flavored runs. Wrapper families include `svdot_f32_mf8`, `svdot_f16_mf8`, `_n_` variants with `mfloat8_t`, and `svdot_lane_*`.
- Dependencies and IR contract: All wrappers emit `@llvm.aarch64.set.fpmr` before calling `@llvm.aarch64.sve.fp8.fdot.*`. Scalar `_n_` forms are expected to lower through `extractelement`, `insertelement`, and `shufflevector` to splat a single FP8 lane across a full SVE vector. Lane forms encode constant immediate indices in the intrinsic call.
- Integration role: Guards three frontend behaviors at once: feature gating for FP8 dot extensions, FPMR setup, and scalar/lane argument lowering conventions.
- Risks: The test is highly structural; any future canonicalization of scalar splats or lane lowering may invalidate checks without changing semantics. C++ RUN lines use SME-specific feature spellings rather than plain SVE ones, so failures may be mode-specific.
- Study notes: This file is a good reference for how Clang lowers scalar ACLE FP8 operands: they are not special LLVM scalar operands, but expanded into vector splats before the FP8 intrinsic call.
