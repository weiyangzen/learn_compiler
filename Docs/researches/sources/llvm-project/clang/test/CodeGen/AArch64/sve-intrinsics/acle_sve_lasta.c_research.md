# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lasta.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lasta.c`
- Purpose: Verifies `svlasta_*`, which returns the last active element selected by a predicate.
- Important symbols/config: `MODE_ATTR`, overloaded-form macro, SVE/SME RUN lines, and scalar return-type coverage for integer, float, and bf16.
- Dependencies: `<arm_sve.h>`, `llvm.aarch64.sve.lasta.*`, plus `convert.from.svbool.*` for element widths below 8-bit predicate granularity.
- Integration role: Confirms predicate narrowing and scalar extraction semantics from vectors.
- Risks: `test_svlasta_bf16` expects an implicit-declaration warning, indicating header/API support may lag backend intrinsic support; this makes the test sensitive to header evolution.
- Study notes: Compare with `lastb`; the distinction is entirely in the intrinsic family used after identical predicate conversion patterns.
