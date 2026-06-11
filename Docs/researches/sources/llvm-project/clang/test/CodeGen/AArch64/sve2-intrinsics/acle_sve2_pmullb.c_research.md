# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullb.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullb.c`
- Purpose: Tests bottom-half polynomial multiply-long intrinsics, both explicit `pair` forms and convenience wrappers returning widened element types.
- Important symbols/configuration: Standard SVE2 harness with overloaded names and C++ mangling coverage.
- Dependencies/integration: `svpmullb_pair_*` lowers to `llvm.aarch64.sve.pmullb.pair.*`; `svpmullb_u16/u64` also use the pair intrinsic, then `bitcast` the raw result into widened element types. `_n_` forms splat the scalar before the pair intrinsic.
- Risks/study notes: The bitcasts are the key ABI/tooling detail: the ACLE surface type differs from the raw intrinsic vector element type. This file is a good reference for frontend reinterpretation patterns.
