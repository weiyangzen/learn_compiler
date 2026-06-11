# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qadd.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qadd.c`
- Purpose: exhaustive codegen test for SVE2 saturating add ACLE builtins `svqadd` across signed/unsigned element types, predication modes (`_m`, `_z`, `_x`), and scalar-splat forms (`_n_*`).
- Important symbols/configuration: `SVE_ACLE_FUNC` switches between full and overloaded spellings via `SVE_OVERLOADED_FORMS`; `RUN:` lines cover C/C++ and overloaded/non-overloaded modes under `+sve +sve2`; `CHECK`/`CPP-CHECK` assert emitted LLVM IR.
- Dependencies/integration: depends on `<arm_sve.h>` lowering to `llvm.aarch64.sve.sqadd.*` and `llvm.aarch64.sve.uqadd.*`; wider `svbool_t` is narrowed with `llvm.aarch64.sve.convert.from.svbool.*` for 16/32/64-bit lanes; `_z` forms materialize `select`-zeroing and `_n` forms materialize scalar splats with `insertelement`/`shufflevector`.
- Risks/study notes: strong coverage of predication semantics, but only valid cases are tested, so frontend diagnostics for bad overloads/immediates are not exercised here; stray `CHECKA-LABEL` comments in a few unsigned-32 tests are visible noise and are not referenced by any `RUN:` line.
