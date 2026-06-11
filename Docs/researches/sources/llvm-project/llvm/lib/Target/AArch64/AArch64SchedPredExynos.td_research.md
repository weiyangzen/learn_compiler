# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredExynos.td

Source group: `group-006418-6c33edde8bc5`
Grouped report: `Docs/researches/groups/group-006418-6c33edde8bc5_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredExynos.td`
- **Purpose:** Supplies Exynos-specific scheduling predicates that let Exynos sched models choose fast/slow variants based on opcode form, shift amount, addressing mode, or idiom recognition.
- **Important symbols/configuration:** Core helpers are `ExynosCheckShift`, `ExynosArithFn`/`ExynosArithPred`, `ExynosLogicFn`/`ExynosLogicPred`, `ExynosLogicExFn`, `ExynosScaledIdxFn`, `ExynosFPPred`, `ExynosQFormPred`, and `ExynosResetFn`. `ExynosBranchLinkLRPred` special-cases `BLR LR`.
- **Dependencies/integration:** Built on top of generic predicate primitives from the shared AArch64 predicate layer: opcode classifiers like `IsArithExtOp`, form tests like `CheckQForm`, and register/immediate checks. These predicates are meant to be consumed by Exynos scheduling tables via `SchedWriteVariant` or similar mechanisms.
- **Notable mechanics:** The file encodes “fast” forms narrowly: small LSL shifts, limited extend amounts, scaled/extended register-offset addressing, and zero/reset idioms. `TIIPredicate` is used where the predicate needs opcode-switch logic rather than a single structural check.
- **Risks/study notes:** Operand positions and allowed shift/extend values are hardcoded, so instruction-definition changes can silently invalidate the heuristic. The visible file ends at `ExynosCheapFn` without a matching `MCSchedPredicate` wrapper in this excerpt, so consumers may use the function directly or rely on code outside the snippet.
