# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_clasta.c

Source group: `group-005124-dd109676dcb9`
Grouped report: `Docs/researches/groups/group-005124-dd109676dcb9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_clasta.c`
- Purpose: verifies `svclasta` “last active” selection for vector and scalar-return forms over integer, floating, and bf16 types.
- Important symbols/config: uses `instcombine` in the RUN pipeline; covers vector-return forms (`svclasta_*`) and scalar-return forms (`svclasta_n_*`); bf16 wrappers intentionally carry `expected-warning` for implicit declaration.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.clasta.*`, `clasta.n.*`, `convert.from.svbool`; for some scalar integer forms Clang lowers through floating intrinsics plus `bitcast`.
- Integration role: checks that “last active” lowering preserves fallback/data operand order and that scalar extraction forms return plain scalars, not vectors.
- Risks: the bf16 cases deliberately rely on missing header declarations while still expecting LLVM IR generation, so header/API evolution could invalidate the warning behavior. The integer scalar `n_s16/n_s32/n_s64` paths are subtle because they bitcast through `half/float/double`.
- Study notes: the bitcast-based scalar integer lowering is the most non-obvious part of the file; it reflects IR intrinsic availability by bitwidth, not source-language type identity.
