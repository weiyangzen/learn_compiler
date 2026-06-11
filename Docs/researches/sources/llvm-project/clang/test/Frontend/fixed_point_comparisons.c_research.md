# Research: sources/llvm-project/clang/test/Frontend/fixed_point_comparisons.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_comparisons.c`
- Purpose: verifies lowering of fixed-point comparisons, both constant-folded globals and runtime `icmp` generation.
- Important symbols: many `_Bool` globals for folded results, plus functions `TestComparisons`, `TestIntComparisons`, `TestComparisonSignage`, `TestSaturationComparisons`, `StoreBooleanResult`.
- Dependencies/config: runs in normal and padded-unsigned modes, and repeats both with `-fexperimental-new-constant-interpreter`.
- Integration role: checks operand normalization before comparison, signed vs unsigned predicate choice (`sgt` vs `ugt` etc.), int promotions, enum/bool handling, and boolean result materialization back into `int`.
- Risks: this file is sensitive to exact conversion width choice and to constant interpreter/frontend parity; it also encodes a visible mode-dependent equality outcome for `2.6hk` vs `2.6uhk`.
- Study notes: the runtime checks are valuable because they show comparison lowering directly, without arithmetic write-back noise.
