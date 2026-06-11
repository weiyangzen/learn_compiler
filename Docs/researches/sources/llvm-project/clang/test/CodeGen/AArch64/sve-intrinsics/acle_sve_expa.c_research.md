# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_expa.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_expa.c`
- Purpose: tests `svexpa_*` lowering, the SVE floating exponential-approximation lookup operation.
- Important symbols/config: `STREAMING` expands to `__arm_streaming` under SME; `RUN` lines include both plain `+sve` and `+ssve-fexpa +sme2 +sme`, indicating the builtin must remain accepted across those feature sets.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.fexpa.x.*` for f16/f32/f64, taking unsigned integer vectors as input and returning floating vectors.
- Integration role: validates direct one-to-one lowering from ACLE builtin to target intrinsic without extra mask handling or scalar preparation.
- Risks: feature gating is the main sensitivity here; if frontend availability rules or required target features change, these tests will fail even if intrinsic lowering remains correct.
- Study notes: this is one of the simpler ACLE tests in the group, useful as a baseline for direct builtin-to-intrinsic mappings.
