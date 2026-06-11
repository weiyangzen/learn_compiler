# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqmovn.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vqmovn.c`
- Purpose: Tests saturating narrowing moves, including signed-to-signed, unsigned-to-unsigned, and signed-to-unsigned (`vqmovun*`) forms, for both bottom/top insertion and predication.
- Important symbols/config: `vqmovnbq_*`, `vqmovntq_*`, `vqmovunbq_*`, `vqmovuntq_*`, plus `_m` forms. All lower to `llvm.arm.mve.vqmovn*` with three mode bits that encode destination signedness, source signedness, and bottom/top placement.
- Dependencies: `<arm_mve.h>`, `+mve`, `mem2reg`.
- Integration role: Validates that several distinct C APIs are normalized onto a single intrinsic family with flag-based mode selection, including masked narrowing via `llvm.arm.mve.vqmovn.predicated.*`.
- Risks: This file is dense with mode-bit combinations; signed-to-unsigned cases are especially easy to misread because they differ from unsigned-to-unsigned by only one flag. Since everything shares the same intrinsic name, the checks rely heavily on those flags.
- Study notes: The visible three-flag scheme is the main takeaway: destination signedness, source signedness, and low/top placement are all encoded numerically rather than by separate intrinsic names.
