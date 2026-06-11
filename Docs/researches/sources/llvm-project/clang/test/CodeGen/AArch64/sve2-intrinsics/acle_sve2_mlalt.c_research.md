# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlalt.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_mlalt.c`
- Purpose: Same test shape as `mlalb`, but for top-half widening multiply-accumulate intrinsics `svmlalt*`.
- Important symbols/configuration: Same ACLE macro pattern and `RUN` matrix; uses `+sve +sve2` and checks both C and C++ mangled entry points.
- Dependencies/integration: Confirms lowering to `llvm.aarch64.sve.{smlalt,umlalt,fmlalt}`. Scalar forms are expanded to splats before the intrinsic call; lane forms pass constant lane immediates.
- Risks/study notes: Together with `mlalb.c`, this separates bottom/top half lowering. Regressions here would usually be intrinsic misselection, wrong lane encoding, or broken overloaded-name resolution.
