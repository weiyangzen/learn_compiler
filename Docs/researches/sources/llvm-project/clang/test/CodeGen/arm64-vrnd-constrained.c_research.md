# Research: sources/llvm-project/clang/test/CodeGen/arm64-vrnd-constrained.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-vrnd-constrained.c`
Purpose: compares normal and strict-FP lowering for NEON rounding intrinsics on `float64x2_t`. Important symbols are `rnd5`, `rnd13`, `rnd18`, `rnd22`, and `rnd25`; configuration difference is `-ffp-exception-behavior=strict`, which should swap plain `llvm.trunc/floor/ceil/round/rint` for `llvm.experimental.constrained.*` with strict exception metadata. Dependency is `arm_neon.h`. Integration role: enforces that strict FP modes propagate through ACLE vector builtins. Risk/study note: `vrndxq_f64` is the most nuanced case because constrained `rint` needs explicit rounding-mode metadata.
