# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllt.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllt.c`
- Purpose: Mirrors `shllb` coverage for `svshllt*_n_*`, checking shift-left-long on the upper/top half lowers to `llvm.aarch64.sve.{s,u}shllt.*`.
- Important symbols/config: Same macro and `RUN` structure as `shllb.c`; signed and unsigned variants each test two immediates per element width.
- Dependencies: `arm_sve.h`, SVE2 target features, LLVM intrinsics `sshllt` / `ushllt`, `FileCheck`.
- Integration role: Paired with `shllb.c` to ensure both half-selecting ACLE spellings dispatch to distinct IR intrinsics.
- Risks: Coverage is narrow and shape-based; if semantics changed but intrinsic names remained stable, this file would not catch it.
- Study notes: The only meaningful delta from `shllb.c` is the intrinsic family name; useful as a template for half-lane operation tests.
