# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_fmla.c

Source group: `group-005105-63819c5586e2`
Grouped report: `Docs/researches/groups/group-005105-63819c5586e2_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fp8-intrinsics/acle_sve2_fp8_fmla.c`
- Purpose: Verifies FP8 fused multiply-accumulate ACLE intrinsics for half-precision (`svmlalb/svmlalt`) and single-precision wide forms (`svmlallbb/bt/tb/tt`), including scalar-broadcast and lane variants.
- Important symbols/configuration: Requires `+fp8 +fp8fma` for SVE and `+ssve-fp8fma` in SME-flavored runs. Uses the same header/macro/`STREAMING` scaffold as neighboring files. Wrappers cover bottom/top half selection and lane-immediate forms.
- Dependencies and IR contract: Each function must call `@llvm.aarch64.set.fpmr` and then the matching intrinsic such as `@llvm.aarch64.sve.fp8.fmlalb.*`, `fmlalt.*`, or `fmlallbb/bt/tb/tt.*`. `_n_` variants again rely on scalar-to-vector splat lowering.
- Integration role: This is the widest FP8 arithmetic coverage in the set, tying ACLE surface names to a large family of LLVM FP8 FMA intrinsics and immediate lane encodings.
- Risks: `test_svmlallbt_f32_mf8` visibly ignores its `zn` parameter and calls `svmlallbt` with `(zda, zm, zm, fpm)`; the check also expects both source operands to be `ZM`. That could be an intentional regression test, but as written it reduces coverage for the real `(zn, zm)` path and is a likely review point.
- Study notes: The suffixes matter: `lb/lt` families accumulate into `f16`, while `ll**` families widen into `f32`. The four `bb/bt/tb/tt` combinations appear to systematically test source-half selection; lane forms pin the immediate to `7` in this file.
