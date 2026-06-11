# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrev.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vrev.c`
- Purpose: Verifies byte/halfword/word reversal intrinsics for MVE, both as pure shuffles and as predicated `m`/`x` forms.
- Important symbols/config: `vrev16q_*`, `vrev32q_*`, `vrev64q_*` and matching `_m_` / `_x_` tests; second run uses `mem2reg,sroa,early-cse<>` for polymorphic mode.
- Dependencies: `<arm_mve.h>`; plain IR uses `shufflevector`; predicated forms use `llvm.arm.mve.vrev.predicated.*` with immediate widths `16/32/64` and predicate conversion intrinsics.
- Integration role: Ensures Clang folds non-predicated reversals into canonical lane shuffles and uses the correct predicated intrinsic shape for masked and “don’t care inactive” APIs.
- Risks: `_x_` forms intentionally use `undef` inactive lanes, so tests rely on that exact ABI/semantic choice; changes in canonical IR around `undef` could require updates.
- Study notes: This file is useful for distinguishing three behaviors: direct shuffle for unconditional ops, `inactive` passthrough for `_m`, and `undef` inactive lanes for `_x`.
